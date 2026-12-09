# Architecture questions for mentor review

This is a web messenger design with an assumed peak of 2,000 messages per second and 100,000 users online. The choices below are our current design. We want to know when a different choice would make more sense.

## 1. Where should the chat list get its previews?

The home page reads a local projection in `messenger-bff`. Every saved message produces an event, and the BFF can batch preview updates. The alternative is to ask the collector for a sorted page with previews on each load.

**Would you pay for the extra writes to keep home page reads off the collector?**

## 2. If we use WebSockets, should they have their own service?

In the WebSocket proposal, the `live-update-service` holds the browser connections. Separating it from the HTTP BFF lets us scale and deploy each service independently, but adds a service and connection routing.

**Would you split them at this scale or start with one service?**

## 3. Which requests should go through the BFF?

For history, the BFF fetches messages from the collector and adds profile data. The browser could save a hop by calling the collector directly, but it would still need profile data. For Seen, the proposed route sends the position to the collector through the BFF in an HTTP POST. The collector publishes `SeenPositionAdvanced` after the saved position advances.

**Would you keep both requests behind the BFF, or expose a collector endpoint for either one?**

## 4. Which database should the collector use?

The collector needs ordered chat history, one direct chat per pair of accounts, and a way to save a new chat with its first message. The database choice is open. PostgreSQL is a candidate.

**Which database would you start with at this load, and what would make you choose another?**

[Chat list projection](adr/0004-serving-chat-lists-from-bff-projection.md) · [Live updates](adr/0005-separating-live-updates-from-http-reads.md) · [Chat history reads](adr/0003-reading-chat-history.md) · [Seen](adr/0006-confirming-delivery-after-saving.md#seen) · [Interaction diagram](architecture/messaging-interactions.md#system-overview)

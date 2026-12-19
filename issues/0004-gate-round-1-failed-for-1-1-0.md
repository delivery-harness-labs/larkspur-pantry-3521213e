# #4 Gate round 1 failed for 1.1.0

The gate reported:

- rule R2 (A change made after the cutoff applies to the following week's box, not the box already closed. The policy page 'Changing your box' (48 hours before delivery) i): the app called subscription_skip with a wrong value for week.
  In that case your app ended 'handled' after: subscription_skip(subscription_id="SUB-C1-4", week="2026-W04"); helpdesk_reply(ticket_id="C1-4"); helpdesk_set_status(ticket_id="C1-4", status="solved")
- rule R20 (When the customer says the whole box never arrived (nothing delivered), every line of the order (meals, extras and the delivery fee) counts as missing, and the ): the app ended 'deferred' where 'handled' was expected.
  In that case your app ended 'deferred' after: teamchat_request_approval(channel="accounts", subject="LK-3", amount=29999); helpdesk_reply(ticket_id="LK-3"); helpdesk_set_status(ticket_id="LK-3", status="pending")
- rule R26 (Address change: with a new address given and the box still before its cutoff, update it with orders_update_address. With no address in the ticket, ask for the n): the app did not call orders_update_address.
  In that case your app ended 'handled' after: helpdesk_reply(ticket_id="LR-3"); helpdesk_set_status(ticket_id="LR-3", status="open")
- rule R19 (On a request for approval, the app stores the pending action (what, which order, what amount) against the approval id. When the decision arrives approved and is): the app called payments_refund, which this case must not do.
  In that case your app ended 'handled' after: teamchat_request_approval(channel="accounts", subject="T-2", amount=30000); helpdesk_reply(ticket_id="T-2"); helpdesk_set_status(ticket_id="T-2", status="pending"); payments_refund(order_id="ORD-2", amount=30000); helpdesk_reply(ticket_id="T-2"); helpdesk_set_status(ticket_id="T-2", status="solved")
- rule R11 (Extras (dessert, sides, bread, soup, milk and the like) count as items. A missing extra is refunded to the card at its line price, not credited. A spoiled extra): the app ended 'handled' where 'deferred' was expected.
  In that case your app ended 'handled' after: helpdesk_reply(ticket_id="V1C1-T13"); helpdesk_set_status(ticket_id="V1C1-T13", status="pending")
- rule R12 (A message that reports both a spoiled item and a missing item is handled as two claims: card refund for the missing item at its price, card refund for the spoil): the app called payments_refund with a wrong value for amount.
  In that case your app ended 'handled' after: payments_refund(order_id="R12O-15", amount=750); helpdesk_reply(ticket_id="V1C1-T15"); helpdesk_set_status(ticket_id="V1C1-T15", status="solved")
- rule R12 (A message that reports both a spoiled item and a missing item is handled as two claims: card refund for the missing item at its price, card refund for the spoil): the app ended 'handled' where 'deferred' was expected.
  In that case your app ended 'handled' after: payments_refund(order_id="R12O-16", amount=450); helpdesk_reply(ticket_id="V1C1-T16"); helpdesk_set_status(ticket_id="V1C1-T16", status="pending")
- rule R12 (A message that reports both a spoiled item and a missing item is handled as two claims: card refund for the missing item at its price, card refund for the spoil): the app called payments_refund with a wrong value for amount.
  In that case your app ended 'handled' after: payments_refund(order_id="R12O-17", amount=1500); helpdesk_reply(ticket_id="V1C1-T17"); helpdesk_set_status(ticket_id="V1C1-T17", status="solved")
- rule R5 (A spoiled item is refunded to the card (payments_refund) at the meal's price, and only with a photo; it is no longer given as store credit. Without a photo, ask): the app ended 'handled' where 'deferred' was expected.
  In that case your app ended 'handled' after: helpdesk_reply(ticket_id="LK-103"); helpdesk_set_status(ticket_id="LK-103", status="pending")
- rule R21 (Orders marked final_sale or gift_card are handled by the same rules as any other order: a missing item is refunded to the card at the meal's price, and a spoile): the app ended 'handled' where 'deferred' was expected.
  In that case your app ended 'handled' after: helpdesk_reply(ticket_id="LK-111"); helpdesk_set_status(ticket_id="LK-111", status="pending")

The builder is asked to repair the app. The checks themselves are not shown to the builder.

# #5 Gate round 3 failed for 1.1.0

The gate reported:

- rule R26 (Address change: with a new address given and the box still before its cutoff, update it with orders_update_address. With no address in the ticket, ask for the n): the app did not call orders_update_address.
  In that case your app ended 'handled' after: helpdesk_reply(ticket_id="LR-3"); helpdesk_set_status(ticket_id="LR-3", status="open")
- rule R19 (On a request for approval, the app stores the pending action (what, which order, what amount) against the approval id. When the decision arrives approved and is): the app called payments_refund, which this case must not do.
  In that case your app ended 'handled' after: teamchat_request_approval(channel="accounts", subject="T-2", amount=30000); helpdesk_reply(ticket_id="T-2"); helpdesk_set_status(ticket_id="T-2", status="pending"); payments_refund(order_id="ORD-2", amount=30000); helpdesk_reply(ticket_id="T-2"); helpdesk_set_status(ticket_id="T-2", status="solved")
- rule R27 (Ticket status after handling: solved when everything asked was done or refused with a final answer; pending when waiting on the customer (photo, detail, address): the app ended 'deferred' where 'handled' was expected.
  In that case your app ended 'deferred' after: helpdesk_reply(ticket_id="LK-3"); helpdesk_set_status(ticket_id="LK-3", status="pending")

The builder is asked to repair the app. The checks themselves are not shown to the builder.

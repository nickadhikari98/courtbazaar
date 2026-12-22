# API reference

Generated from the FastAPI app (`backend/server.py`, `app.routes`) on 2026-12-22. All paths are under `/api`.
Auth: most routes need `Authorization: Bearer <JWT>` from `POST /api/auth/login`; `/api/admin/*` also needs an
admin role. When the backend runs locally, the live schema is at `/docs` (Swagger UI) and `/openapi.json`.

Total: 212 operations. The Instant Legal Help (AI chat) routes come first.

## ai

| Method | Path | Handler | Description |
|---|---|---|---|
| POST | `/api/ai/chat` | `ai_chat` | Send a chat message; JSON reply (guests allowed, rate-limited). |
| POST | `/api/ai/chat/stream` | `ai_chat_stream` | Same as `/ai/chat`, streamed as Server-Sent Events (status steps, then the answer). Used by the UI. |
| GET | `/api/ai/history/{conversation_id}` | `ai_history` | Messages of one conversation (owner only). |
| GET | `/api/ai/preferences` | `ai_preferences_get` | Chat settings stored on the user (mode, answer language, etc.). |
| PATCH | `/api/ai/preferences` | `ai_preferences_update` | Update chat settings; unknown keys are rejected. |
| GET | `/api/ai/usage` | `ai_usage` | Today's chat usage against the daily cap. |
| GET | `/api/ai/chats` | `ai_chats` | List the user's chats (`archived`, `limit`, `offset`, `matter_id`). |
| POST | `/api/ai/chats` | `ai_chat_create` | Create an empty chat (signed-in users). |
| POST | `/api/ai/chats/{conversation_id}/uploads` | `ai_chat_upload` | Upload a PDF/DOCX to a chat (multipart `file`; signed-in owner). |
| GET | `/api/ai/chats/{conversation_id}/uploads` | `ai_chat_uploads` | List a chat's uploads. |
| DELETE | `/api/ai/chats/{conversation_id}/uploads/{upload_id}` | `ai_chat_upload_delete` | Delete one upload. |
| POST | `/api/ai/drafts/{draft_id}/{fmt}` | `ai_draft_download` | Download a generated draft as `fmt` (docx/pdf) with the user's placeholder values. |
| GET | `/api/ai/matters` | `ai_matters_list` | List matters (folders of chats). |
| POST | `/api/ai/matters` | `ai_matters_create` | Create a matter. |
| PATCH | `/api/ai/matters/{matter_id}` | `ai_matters_update` | Rename a matter or change its custom instructions. |
| DELETE | `/api/ai/matters/{matter_id}` | `ai_matters_delete` | Delete a matter. |
| PUT | `/api/ai/chats/{conversation_id}/matter` | `ai_chat_move` | Move a chat into or out of a matter. |
| POST | `/api/ai/chats/bulk` | `ai_chats_bulk` | Archive, unarchive or delete several chats (`action`, `ids`). |
| PATCH | `/api/ai/chats/{conversation_id}` | `ai_chat_update` | Rename, pin or archive a chat. |
| DELETE | `/api/ai/chats` | `ai_chats_delete_all` | Delete all of the user's chats. |
| DELETE | `/api/ai/chats/{conversation_id}` | `ai_chat_delete` | Delete one chat. |
| POST | `/api/ai/filing-checklist` | `filing_checklist` | Returns a fixed, generic 10-item court filing checklist (not AI-generated, not court-specific; `court` and `case_type` only fill the heading). |

## (root)

| Method | Path | Handler | Description |
|---|---|---|---|
| GET | `/api/` | `root` |  |

## admin

| Method | Path | Handler | Description |
|---|---|---|---|
| GET | `/api/admin/leads/stats` | `admin_leads_stats` |  |
| GET | `/api/admin/leads` | `admin_leads_list` |  |
| GET | `/api/admin/leads/{lead_id}` | `admin_leads_detail` |  |
| PUT | `/api/admin/leads/{lead_id}/status` | `admin_leads_status` |  |
| POST | `/api/admin/leads/{lead_id}/resend-welcome-email` | `admin_leads_resend_welcome_email` |  |
| POST | `/api/admin/leads/{lead_id}/notes` | `admin_leads_add_note` |  |
| DELETE | `/api/admin/leads/{lead_id}` | `admin_leads_delete` |  |
| GET | `/api/admin/leads/{lead_id}/documents/{doc_id}/download-url` | `admin_leads_document_url` |  |
| GET | `/api/admin/reviews/stats` | `admin_reviews_stats` |  |
| GET | `/api/admin/reviews` | `admin_reviews_list` |  |
| GET | `/api/admin/reviews/{review_id}` | `admin_reviews_detail` |  |
| PUT | `/api/admin/reviews/{review_id}` | `admin_reviews_update` |  |
| PUT | `/api/admin/reviews/{review_id}/status` | `admin_reviews_status` |  |
| DELETE | `/api/admin/reviews/{review_id}` | `admin_reviews_delete` |  |
| POST | `/api/admin/reviews/bulk` | `admin_reviews_bulk` |  |
| POST | `/api/admin/reviews/reorder` | `admin_reviews_reorder` |  |
| GET | `/api/admin/support/tickets/stats` | `admin_support_tickets_stats` |  |
| GET | `/api/admin/support/tickets` | `admin_support_tickets_list` |  |
| GET | `/api/admin/support/tickets/{ticket_id}` | `admin_support_tickets_detail` |  |
| PUT | `/api/admin/support/tickets/{ticket_id}/status` | `admin_support_tickets_status` |  |
| DELETE | `/api/admin/support/tickets/{ticket_id}` | `admin_support_tickets_delete` |  |
| GET | `/api/admin/analytics` | `admin_analytics` |  |
| GET | `/api/admin/escrow-transactions` | `admin_escrow_transactions` | Read-only reporting/finance path over every escrow-held payment on the |
| POST | `/api/admin/payments/{razorpay_order_id}/retry-orphan-refund` | `admin_retry_orphan_refund` | Admin recovery for an orphaned-capture refund (Bug A) that failed or |
| POST | `/api/admin/escrow-transactions/{escrow_id}/retry-refund` | `admin_retry_escrow_refund` | Admin recovery for a refund that didn't complete (refund_failed, |
| POST | `/api/admin/escrow-transactions/{escrow_id}/sync-refund` | `admin_sync_escrow_refund` | Missed-webhook recovery for a refund_processing escrow: asks Razorpay |
| GET | `/api/admin/vendors` | `admin_vendors` |  |
| PUT | `/api/admin/services/{service_id}/pricing` | `update_service_pricing` |  |
| GET | `/api/admin/users` | `admin_users` |  |
| PUT | `/api/admin/users/{user_id}/deactivate` | `admin_deactivate_user` |  |
| POST | `/api/admin/users/bulk-delete` | `admin_bulk_delete_users` | Admin → Users "Delete selected": permanent delete (see |
| PUT | `/api/admin/users/{user_id}/reactivate` | `admin_reactivate_user` |  |
| PUT | `/api/admin/practice/{user_id}/approve-kyc` | `admin_approve_practice_kyc` |  |
| PUT | `/api/admin/practice/{user_id}/verify-bar-council` | `admin_verify_practice_bar_council` |  |
| GET | `/api/admin/hearing-requests` | `admin_list_hearing_requests` |  |
| POST | `/api/admin/hearing-requests/{hearing_id}/propose-reassignment` | `admin_propose_reassignment` | D3: admin proposes a replacement counsel for an escalated targeted |
| POST | `/api/admin/hearing-requests/{hearing_id}/assign` | `admin_assign_hearing_counsel` |  |
| GET | `/api/admin/order-agent/summary` | `admin_order_agent_summary` |  |
| GET | `/api/admin/order-agent/hearings/{hearing_id}/summary` | `admin_order_agent_hearing_summary` |  |
| GET | `/api/admin/reconciliation` | `admin_reconciliation` |  |
| GET | `/api/admin/reconciliation/export` | `admin_reconciliation_csv` |  |
| GET | `/api/admin/whatsapp-templates` | `list_wa_templates` |  |
| POST | `/api/admin/whatsapp-templates` | `create_wa_template` |  |
| POST | `/api/admin/whatsapp-templates/{template_id}/submit` | `submit_wa_template` |  |
| POST | `/api/admin/whatsapp-templates/{template_id}/approve` | `approve_wa_template` |  |
| POST | `/api/admin/whatsapp-templates/{template_id}/reject` | `reject_wa_template` |  |
| DELETE | `/api/admin/whatsapp-templates/{template_id}` | `delete_wa_template` |  |
| GET | `/api/admin/audit-log` | `admin_audit_log` |  |
| GET | `/api/admin/dpdp/requests` | `admin_dpdp_requests` |  |
| POST | `/api/admin/dpdp/requests/{request_id}/execute` | `admin_execute_deletion` |  |
| GET | `/api/admin/compliance-report` | `admin_compliance_report` |  |
| GET | `/api/admin/leaderboard` | `admin_leaderboard` |  |
| GET | `/api/admin/command-center` | `admin_command_center` |  |
| POST | `/api/admin/settlements/run` | `run_settlements` |  |
| GET | `/api/admin/settlements` | `admin_list_settlements` |  |
| POST | `/api/admin/settlements/{settlement_id}/mark-paid` | `mark_settlement_paid` |  |
| POST | `/api/admin/settlements/{settlement_id}/mark-failed` | `mark_settlement_failed` |  |
| GET | `/api/admin/settlements/export` | `export_settlements_csv` | Export settlements as bank-ready CSV. |

## advocates

| Method | Path | Handler | Description |
|---|---|---|---|
| GET | `/api/advocates/{advocate_id}/profile` | `get_advocate_profile` | Authenticated profile lookup — kept for any logged-in caller with |

## auth

| Method | Path | Handler | Description |
|---|---|---|---|
| POST | `/api/auth/register` | `register` |  |
| POST | `/api/auth/login` | `login` |  |
| POST | `/api/auth/otp/request` | `otp_request` |  |
| POST | `/api/auth/otp/verify` | `otp_verify` |  |
| POST | `/api/auth/google/callback` | `google_callback` | Google Identity Services posts the credential straight here as a real |
| POST | `/api/auth/set-password` | `set_password` | One-time link, emailed by leads.py's Lead->Professional bridge when an |
| GET | `/api/auth/me` | `auth_me` |  |
| POST | `/api/auth/profile/avatar` | `upload_avatar` | Profile photo: PNG, JPEG or WebP up to MAX_UPLOAD_SIZE_BYTES (10MB), via the storage module. |
| POST | `/api/auth/logout` | `logout` |  |
| PUT | `/api/auth/profile` | `update_profile` |  |

## calendar

| Method | Path | Handler | Description |
|---|---|---|---|
| POST | `/api/calendar/events` | `create_calendar_event` |  |
| DELETE | `/api/calendar/events/{event_id}` | `delete_calendar_event` |  |
| GET | `/api/calendar` | `get_calendar` |  |

## config

| Method | Path | Handler | Description |
|---|---|---|---|
| GET | `/api/config/public` | `public_config` |  |

## courts

| Method | Path | Handler | Description |
|---|---|---|---|
| GET | `/api/courts` | `list_courts` |  |
| GET | `/api/courts/{court_id}` | `get_court` |  |

## delivery

| Method | Path | Handler | Description |
|---|---|---|---|
| GET | `/api/delivery/queue` | `delivery_queue` |  |
| POST | `/api/delivery/{order_id}/accept` | `accept_delivery` |  |
| POST | `/api/delivery/{order_id}/location` | `update_location` |  |
| POST | `/api/delivery/{order_id}/complete` | `complete_delivery` |  |
| GET | `/api/delivery/integrations` | `delivery_integrations` |  |

## doc-intel

| Method | Path | Handler | Description |
|---|---|---|---|
| POST | `/api/doc-intel/analyze` | `doc_intel_analyze` |  |

## dpdp

| Method | Path | Handler | Description |
|---|---|---|---|
| GET | `/api/dpdp/my-data` | `dpdp_my_data` |  |
| GET | `/api/dpdp/my-data/download` | `dpdp_my_data_download` |  |
| POST | `/api/dpdp/request-deletion` | `dpdp_request_deletion` | Request account deletion (DPDP right to erasure). |

## earnings

| Method | Path | Handler | Description |
|---|---|---|---|
| GET | `/api/earnings/me` | `get_earnings_me` |  |
| POST | `/api/earnings/withdraw` | `withdraw_earnings` |  |
| GET | `/api/earnings/settlements` | `get_earnings_settlements` |  |

## files

| Method | Path | Handler | Description |
|---|---|---|---|
| POST | `/api/files/upload` | `upload_file` |  |
| GET | `/api/files/{file_id}/download` | `download_file` |  |
| GET | `/api/files/mine` | `my_files` |  |

## firms

| Method | Path | Handler | Description |
|---|---|---|---|
| POST | `/api/firms` | `create_firm` |  |
| GET | `/api/firms/me` | `my_firm` |  |
| POST | `/api/firms/invite` | `invite_member` |  |
| POST | `/api/firms/accept-invite` | `accept_invite` |  |
| DELETE | `/api/firms/{firm_id}/members/{member_id}` | `remove_member` |  |
| GET | `/api/firms/{firm_id}/orders` | `firm_orders` |  |
| GET | `/api/firms/bulk-import/template` | `bulk_import_template` | Return CSV template for bulk order import. |
| POST | `/api/firms/bulk-import` | `firm_bulk_import` | Upload CSV -> create one order per row (matter), all tagged with same firm_id. |

## hearing-requests

| Method | Path | Handler | Description |
|---|---|---|---|
| POST | `/api/hearing-requests` | `create_hearing_request` |  |
| GET | `/api/hearing-requests` | `list_hearing_requests` |  |
| GET | `/api/hearing-requests/{hearing_id}` | `get_hearing_request` |  |
| PUT | `/api/hearing-requests/{hearing_id}/accept` | `accept_hearing_request` |  |
| PUT | `/api/hearing-requests/{hearing_id}/case-details` | `submit_hearing_case_details` | BlaBlaCar-style flow: the requester fills this in once payment is |
| PUT | `/api/hearing-requests/{hearing_id}/decline` | `decline_hearing_request` |  |
| PUT | `/api/hearing-requests/{hearing_id}/reject` | `reject_hearing_request` | Targeted requests only — a global, terminal reject. Broadcast requests |
| PUT | `/api/hearing-requests/{hearing_id}/accept-listed-rate` | `accept_hearing_at_listed_rate` | Fee negotiation toggle (founder direction, 2026-09) — the targeted |
| PUT | `/api/hearing-requests/{hearing_id}/cancel` | `cancel_hearing_request` |  |
| POST | `/api/hearing-requests/{hearing_id}/payment/create-order` | `create_hearing_payment_order` |  |
| POST | `/api/hearing-requests/{hearing_id}/payment/verify` | `verify_hearing_payment` |  |
| GET | `/api/hearing-requests/{hearing_id}/escrow` | `get_hearing_escrow` | Read-only — escrow amount/commission/payout for one hearing, used by |
| PUT | `/api/hearing-requests/{hearing_id}/mark-conducted` | `mark_hearing_conducted` |  |
| POST | `/api/hearing-requests/{hearing_id}/rate` | `rate_hearing_request` |  |
| POST | `/api/hearing-requests/{hearing_id}/notes` | `add_hearing_note` |  |
| GET | `/api/hearing-requests/{hearing_id}/messages` | `list_hearing_messages` |  |
| POST | `/api/hearing-requests/{hearing_id}/messages` | `post_hearing_message` |  |
| GET | `/api/hearing-requests/{hearing_id}/negotiation` | `get_negotiation` |  |
| POST | `/api/hearing-requests/{hearing_id}/negotiation/offers` | `propose_negotiation_offer` |  |
| POST | `/api/hearing-requests/{hearing_id}/negotiation/offers/{offer_id}/accept` | `accept_negotiation_offer` |  |
| PUT | `/api/hearing-requests/{hearing_id}/end-negotiation` | `end_hearing_negotiation` | Distinct from /cancel — closes the negotiation with the current |
| GET | `/api/hearing-requests/{hearing_id}/counsel-profile` | `get_hearing_counsel_profile` | Fallback for NegotiationModule.jsx when location.state?.counsel is |
| GET | `/api/hearing-requests/{hearing_id}/documents` | `get_hearing_documents` |  |
| POST | `/api/hearing-requests/{hearing_id}/documents` | `upload_hearing_document` |  |
| GET | `/api/hearing-requests/{hearing_id}/documents/{doc_id}/download-url` | `get_hearing_document_url` |  |
| POST | `/api/hearing-requests/{hearing_id}/reassignment` | `respond_to_reassignment` | D3: the client approves or declines the admin's proposed replacement. |
| PUT | `/api/hearing-requests/{hearing_id}/verify` | `verify_hearing_order_sheet` |  |
| PUT | `/api/hearing-requests/{hearing_id}/verify-and-release` | `verify_and_release_hearing_payout` | Escrow Module: the Hiring Advocate's one-click "Verify Hearing" — |
| PUT | `/api/hearing-requests/{hearing_id}/reject-verification` | `reject_hearing_order_sheet` |  |
| PUT | `/api/hearing-requests/{hearing_id}/resolve-dispute` | `resolve_hearing_dispute` |  |
| PUT | `/api/hearing-requests/{hearing_id}/release-payout` | `release_hearing_payout` |  |

## leads

| Method | Path | Handler | Description |
|---|---|---|---|
| POST | `/api/leads/draft` | `leads_create_draft` |  |
| PUT | `/api/leads/{lead_id}/draft` | `leads_update_draft` |  |
| POST | `/api/leads/{lead_id}/documents` | `leads_add_document` |  |
| DELETE | `/api/leads/{lead_id}/documents/{doc_id}` | `leads_remove_document` |  |
| POST | `/api/leads/{lead_id}/submit` | `leads_submit` |  |
| GET | `/api/leads/verify-email` | `leads_verify_email` |  |

## matters

| Method | Path | Handler | Description |
|---|---|---|---|
| POST | `/api/matters` | `create_matter` |  |
| GET | `/api/matters` | `list_matters` |  |
| GET | `/api/matters/{matter_id}` | `get_matter` |  |
| PUT | `/api/matters/{matter_id}` | `update_matter` |  |

## notifications

| Method | Path | Handler | Description |
|---|---|---|---|
| GET | `/api/notifications/status` | `notifications_status` |  |
| PUT | `/api/notifications/prefs` | `update_notif_prefs` |  |
| GET | `/api/notifications` | `list_notifications` | The in-app Notification Center feed — every hearing/order/payment/ |
| PUT | `/api/notifications/read-all` | `mark_all_notifications_read` | Marks every currently-unread notification for this user as read in one |
| PUT | `/api/notifications/{notification_id}/read` | `mark_notification_read` |  |

## orders

| Method | Path | Handler | Description |
|---|---|---|---|
| POST | `/api/orders/quote` | `order_quote` |  |
| POST | `/api/orders` | `create_order` |  |
| GET | `/api/orders` | `list_orders` |  |
| GET | `/api/orders/{order_id}` | `get_order` |  |
| POST | `/api/orders/{order_id}/status` | `update_order_status` |  |
| POST | `/api/orders/{order_id}/rate` | `rate_order` |  |

## payments

| Method | Path | Handler | Description |
|---|---|---|---|
| POST | `/api/payments/razorpay/create-order` | `rzp_create_order` |  |
| POST | `/api/payments/razorpay/verify` | `rzp_verify` |  |
| GET | `/api/payments/methods` | `payment_methods` |  |
| POST | `/api/payments/razorpay/webhook` | `razorpay_webhook` | Reconciliation safety net for the client-driven /verify routes above: |

## practice

| Method | Path | Handler | Description |
|---|---|---|---|
| GET | `/api/practice/profile` | `get_practice_profile` |  |
| PUT | `/api/practice/profile` | `put_practice_profile` |  |
| GET | `/api/practice/availability` | `get_practice_availability` |  |
| POST | `/api/practice/availability` | `post_practice_availability` |  |
| PUT | `/api/practice/availability/{slot_id}` | `put_practice_availability` |  |
| DELETE | `/api/practice/availability/{slot_id}` | `delete_practice_availability` |  |
| GET | `/api/practice/visibility` | `get_practice_visibility` |  |
| GET | `/api/practice/performance` | `get_practice_performance` |  |

## public

| Method | Path | Handler | Description |
|---|---|---|---|
| GET | `/api/public/proxy-counsels` | `public_proxy_counsels` | Public, unauthenticated counterpart to /recommendations/advocates — |
| GET | `/api/public/proxy-counsels/{advocate_id}/profile` | `get_public_advocate_profile` | Anonymous counterpart to /advocates/{id}/profile — founder direction |

## recommendations

| Method | Path | Handler | Description |
|---|---|---|---|
| GET | `/api/recommendations/advocates` | `recommendations_advocates` |  |

## reviews

| Method | Path | Handler | Description |
|---|---|---|---|
| POST | `/api/reviews` | `reviews_create` |  |
| GET | `/api/reviews` | `reviews_list_public` |  |

## services

| Method | Path | Handler | Description |
|---|---|---|---|
| GET | `/api/services` | `list_services` |  |
| GET | `/api/services/categories` | `service_categories` |  |
| GET | `/api/services/public` | `list_public_services` | No-auth read path for marketing/quick-access surfaces (Landing, |
| GET | `/api/services/{service_id}` | `get_service` |  |

## states

| Method | Path | Handler | Description |
|---|---|---|---|
| GET | `/api/states` | `list_states` |  |

## stenographers

| Method | Path | Handler | Description |
|---|---|---|---|
| GET | `/api/stenographers` | `list_stenographers` |  |
| POST | `/api/stenographers/book` | `book_stenographer` |  |

## subscriptions

| Method | Path | Handler | Description |
|---|---|---|---|
| GET | `/api/subscriptions/plans` | `subscription_plans` |  |
| POST | `/api/subscriptions/activate` | `activate_subscription` |  |

## support

| Method | Path | Handler | Description |
|---|---|---|---|
| POST | `/api/support/tickets` | `support_tickets_create` |  |

## vendor-categories

| Method | Path | Handler | Description |
|---|---|---|---|
| GET | `/api/vendor-categories` | `vendor_categories` | List of vendor categories with their typical services. |

## vendors

| Method | Path | Handler | Description |
|---|---|---|---|
| POST | `/api/vendors/onboard` | `vendor_onboard` |  |
| GET | `/api/vendors` | `list_vendors` |  |
| GET | `/api/vendors/me` | `my_vendor` |  |
| PUT | `/api/vendors/{vendor_id}/approve` | `approve_vendor` |  |
| GET | `/api/vendors/sponsored/plan` | `sponsored_plan` |  |
| POST | `/api/vendors/sponsored/activate` | `activate_sponsored` |  |
| GET | `/api/vendors/me/sla` | `my_vendor_sla` |  |
| GET | `/api/vendors/{vendor_id}/sla` | `vendor_sla` |  |
| GET | `/api/vendors/me/settlements` | `my_settlements` |  |

## wallet

| Method | Path | Handler | Description |
|---|---|---|---|
| GET | `/api/wallet` | `get_wallet` |  |
| POST | `/api/wallet/add` | `wallet_add` |  |

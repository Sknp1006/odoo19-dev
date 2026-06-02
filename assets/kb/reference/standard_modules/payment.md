<!-- Based on Odoo 19 Documentation by Odoo SA, licensed under CC BY-SA 4.0 -->
# Payment Module Reference

API reference for the `Payment` module. See Odoo source code for full docstrings.

## Payment Method.Rst

**Class:** `PaymentMethod` (`odoo.addons.payment.models.payment_method.PaymentMethod`)

**Methods:**
- `_get_compatible_payment_methods()`
- `_get_from_code()`

## Payment Provider.Rst

**Class:** `PaymentProvider` (`odoo.addons.payment.models.payment_provider.PaymentProvider`)

**Methods:**
- `_build_request_auth()`
- `_build_request_headers()`
- `_build_request_url()`
- `_compute_feature_support_fields()`
- `_get_code()`
- `_get_compatible_providers()`
- `_get_default_payment_method_codes()`
- `_get_redirect_form_view()`
- `_get_provider_domain()`
- `_get_removal_values()`
- `_get_supported_currencies()`
- `_get_validation_amount()`
- `_get_validation_currency()`
- `_is_tokenization_required()`
- `_parse_response_content()`
- `_parse_response_error()`
- `_send_api_request()`
- `_should_build_inline_form()`

## Payment Token.Rst

**Methods:**
- `_get_available_tokens()`
- `_build_display_name()`
- `_get_specific_create_values()`
- `_handle_archiving()`
- `get_linked_records_info()`

## Payment Transaction.Rst

**Methods:**
- `_apply_updates()`
- `_compute_reference()`
- `_compute_reference_prefix()`
- `_extract_amount_data()`
- `_extract_reference()`
- `_extract_token_values()`
- `_get_specific_create_values()`
- `_get_specific_processing_values()`
- `_get_specific_rendering_values()`
- `_process()`
- `_search_by_reference()`
- `_send_api_request()`
- `_send_capture_request()`
- `_send_payment_request()`
- `_send_refund_request()`
- `_send_void_request()`
- `_set_authorized()`
- `_set_canceled()`
- `_set_done()`
- `_set_error()`
- `_set_pending()`

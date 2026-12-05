# Changelog

## [Unreleased]
### Added
- `existing_user_pool_id` (opcional) en cada entrada de `user_pools`: si se define, el módulo no crea `aws_cognito_user_pool` ni `aws_cognito_user_pool_domain` para esa entrada y crea los clientes, resource servers e identity providers sobre ese User Pool. El output `user_pool_ids` devuelve el ID recibido para esas entradas.
- Validaciones: una entrada con `existing_user_pool_id` rechaza los campos que describen el pool (`name`, `alias_attributes`, `auto_verified_attributes`, `password_policy`, `domain`, `certificate_arn`, `admin_create_user_config`, `user_attribute_update_settings`, `lambda_config`, `pre_token_generation_config`); una entrada sin él sigue exigiendo `name`, `alias_attributes`, `auto_verified_attributes`, `password_policy` y `domain`; el ID debe tener formato de User Pool de Cognito.
- Tests con `terraform test` y `mock_provider` en `tests/`: retrocompatibilidad con v1.1.0 y comportamiento de `existing_user_pool_id`.

### Changed
- `name`, `alias_attributes`, `auto_verified_attributes`, `password_policy` y `domain` pasan a `optional(..., null)` en el tipo de `user_pools` (se siguen exigiendo mediante `validation` cuando no hay `existing_user_pool_id`).
- Descripciones de los outputs `user_pool_ids`, `user_pool_arns` y `user_pool_domains`.

### Compatibilidad
- Sin cambios para consumidores existentes: con la configuración actual el plan es el mismo (mismos recursos, mismas claves de `for_each`, mismos nombres y atributos). No se renombra ni elimina nada y no cambian `required_version` ni la versión mínima del provider. Los cinco campos que pasaron a opcionales siguen siendo obligatorios para quien no usa `existing_user_pool_id` (ahora lo exige una `validation` con mensaje propio en lugar del chequeo de tipo).
- `user_pool_arns` y `user_pool_domains` no incluyen las entradas con `existing_user_pool_id` (no hay recurso del módulo).

# Servicio de Compras

Módulo de Compras de la plataforma de Inventario y Compras. Gestiona órdenes de compra, sus líneas y estados, y permite consultar el historial.

## Alcance

El servicio gestiona órdenes de compra, sus líneas, las transiciones de estado y la consulta histórica. La autenticación depende de Administración y los consumidores de Kafka mantienen las proyecciones de usuarios y productos que usa Compras.

## Procedencia

- Responsable en GitHub: `gust2050308`.
- Monorepo: [plataforma-inventario-compras](https://github.com/AlexAviles345/plataforma-inventario-compras).
- Rama de origen: `experiment/split-apps-without-gateway`.
- Commit de origen: [`77f3c77e27b1459f140d6d8af593eb9911ed670e`](https://github.com/AlexAviles345/plataforma-inventario-compras/commit/77f3c77e27b1459f140d6d8af593eb9911ed670e).
- El cliente se incorporará desde `apps/frontend/purchases-app` a `client/`.
- El servidor Django se incorporará desde `apps/backend/purchases-service` a `server/`, junto con sus migraciones y consumidores.

En desarrollo, Compras usa un PostgreSQL local. En test y producción, usa el único servidor PostgreSQL que administra Administración (proyecto `td-postgres`, red `td-postgres`), común a los dos ambientes: test usa la base `purchases_db_test` con `purchases_user_test` y prod `purchases_db_prod` con `purchases_user_prod`, sin acceso entre ellas.

## CI y Jenkins

GitHub Actions ejecuta el check `application-ci` en los PR y pushes de `develop`, `test` y `prod`. Valida la configuración de Docker Compose, el lint y la compilación del cliente, y la sintaxis Python del servidor.

Configurar dos jobs de tipo Pipeline script from SCM sobre el `Built-In Node`
predeterminado, con Git, Node 24 y Docker Compose v2. Los Jenkinsfiles usan
`agent any`, por lo que no requieren una etiqueta personalizada. Mantener un
solo ejecutor para evitar compilaciones simultáneas en la EC2.

| Ambiente | Rama SCM | Script Path | Credencial Secret file |
| --- | --- | --- | --- |
| Test | `*/test` | `Jenkinsfile.test` | `purchases-test-env` |
| Producción | `*/prod` | `Jenkinsfile.prod` | `purchases-prod-env` |

Cada credencial se completa en Jenkins a partir del [ejemplo de test](environments/deployment/.env.test.example) o de [producción](environments/deployment/.env.prod.example). Usar también una credencial de checkout de GitHub en el SCM del job. Mantener los env-files reales fuera del repositorio.

Desplegar Compras después de Administración e Inventario. Solo el job de test carga las órdenes demo.

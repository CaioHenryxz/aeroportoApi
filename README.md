# API de consulta de aeroportos

API Spring Boot para consultar aeroportos por cidade, país e código IATA. O projeto inclui um perfil de teste e dados de carga em SQL.

## Recursos da API

- `GET /airports/airport`
- `GET /airports/city/{cityName}`
- `GET /airports/country/{countryName}`
- `GET /airports/iatacode/{iataCode}`

## Executar localmente

Use o JDK 21. Para usar a configuração de teste, defina `$env:SPRING_PROFILES_ACTIVE = "test"` no PowerShell. As configurações ficam em [src/main/resources](src/main/resources).

No PowerShell, execute na raiz:

```powershell
.\mvnw.cmd spring-boot:run
```

No Linux ou macOS, use `sh mvnw spring-boot:run`. Para hospedagem, planeje um serviço com runtime Java e configure a conexão com o banco no ambiente de destino.

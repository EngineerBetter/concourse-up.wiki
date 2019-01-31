Current system test coverage

| **Feature** | **AWS** | **GCP** |
|:-|:-:|:-:|
| Concourse IP whitelisting | system-test | system-test |
| Credhub | system-test | system-test |
| Custom domains | system-test/letsencrypt | system-test |
| Custom tagging | options-and-destroy | options-and-destroy |
| Custom TLS certificates | system-test | system-test |
| Database vertical scaling | **-** | **-** |
| GitHub authentication | options-and-destroy | options-and-destroy |
| Grafana | system-test | system-test |
| Interruptable worker support | system-test* | system-test* |
| Letsencrypt integration | letsencrypt | letsencrypt |
| Namespace support | **-** | **-** |
| Region selection | options-and-destroy/m5 | options-and-destroy |
| Retrieving deployment information | system-test | system-test |
| Retrieving deployment information as shell exports | system-test | system-test |
| Retrieving deployment information in JSON | system-test | system-test |
| Retrieving director NATS cert expiration | system-test | system-test |
| Rotating director NATS cert | system-test | system-test |
|Update support | update | update |
| Teardown deployment | all | all |
| Web server vertical scaling | **-** | **-** |
| Worker horizontal scaling | system-test | system-test |
| Worker type selection | m5 | **N/A** |
| Worker vertical scaling | system-test | system-test |
| Zone selection | **-** | **-** |

\* We use `--spot=false` in `system-test` but don't verify that standard instances are being deployed.
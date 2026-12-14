[![REUSE status](https://api.reuse.software/badge/github.com/cap-java/cds-feature-advanced-event-mesh)](https://api.reuse.software/info/github.com/cap-java/cds-feature-advanced-event-mesh)
[![Main build and deploy](https://github.com/cap-java/cds-feature-advanced-event-mesh/actions/workflows/main-build.yml/badge.svg)](https://github.com/cap-java/cds-feature-advanced-event-mesh/actions/workflows/main-build.yml)
[![Deploy to Artifactory](https://github.com/cap-java/cds-feature-advanced-event-mesh/actions/workflows/main-build-and-deploy.yml/badge.svg)](https://github.com/cap-java/cds-feature-advanced-event-mesh/actions/workflows/main-build-and-deploy.yml)

# cds-feature-advanced-event-mesh



## About this project

CDS plugin providing integration with SAP Integration Suite, advanced event mesh.



## Table of Contents

- [About this project](#about-this-project)
- [Requirements](#requirements)
- [Setup](#setup)
  - [Setting Up the Broker](#setting-up-the-broker)
  - [Broker Validation](#broker-validation)
- [Support, Feedback, Contributing](#support-feedback-contributing)
- [Security / Disclosure](#security--disclosure)
- [Code of Conduct](#code-of-conduct)
- [Licensing](#licensing)



## Requirements

See [Getting Started](https://cap.cloud.sap/docs/get-started/in-a-nutshell?impl-variant=java) on how to jumpstart your development and grow as you go with SAP Cloud Application Programming Model (CAP).
To learn about messaging in CAP, please consult the guide on [Events & Messaging](https://cap.cloud.sap/docs/guides/messaging/).



## Setup

Install the plugin by adding it to the dependencies of your CAP Java project:

```xml
<!-- srv/pom.xml -->
<dependency>
  <groupId>com.sap.cds</groupId>
  <artifactId>cds-feature-advanced-event-mesh</artifactId>
  <version>${latest-version}</version>
</dependency>
```

The latest version can be found in the [changelog](./CHANGELOG.md) or in the [Maven Central Repository](https://central.sonatype.com/artifact/com.sap.cds/cds-feature-advanced-event-mesh/versions).
The usage of CAP Java plugins is described in the [CAP Java Documentation](https://cap.cloud.sap/docs/java/building-plugins#reference-the-new-cds-model-in-an-existing-cap-java-project).

Then, set the `kind` of your messaging service to `aem`:

```yaml
# srv/src/main/resources/application.yaml
cds:
  messaging.services:
  - name: "messaging-name"
    kind: "aem"
```


### Setting Up the Broker

The broker itself must be created manually in SAP Integration Suite, advanced event mesh and trust must be established to the respective application in [SAP Cloud Identity Services](https://help.sap.com/docs/cloud-identity-services/cloud-identity-services), both for the Solace broker and the [SEMP API](https://docs.solace.com/Admin/SEMP/Using-SEMP.htm).
For details, please consult SAP Integration Suite, advanced event mesh's documentation at [help.pubsub.em.services.cloud.sap](https://help.pubsub.em.services.cloud.sap/Get-Started/get-started-lp.htm) and [help.sap.com](https://help.sap.com/docs/sap-integration-suite/advanced-event-mesh).

Specifically, you need to configure SAP Integration Suite, advanced event mesh to allow your CAP application to connect to the broker.
For this, follow guide [CAP Plugin for SAP Integration Suite, Advanced Event Mesh](https://help.sap.com/docs/sap-integration-suite/advanced-event-mesh/cap-plugin-for-sap-integration-suite-advanced-event-mesh).

Finally, the broker's credentials must be provided via a [user-provided service instance](https://docs.cloudfoundry.org/devguide/services/user-provided.html) with the name `advanced-event-mesh` and credentials in the following format:

```jsonc
{
  "authentication-service": {
    "tokenendpoint": "https://<ias host>/oauth2/token",
    "clientid": "<client id>",
    "clientsecret": "<client secret>"
  },
  "endpoints": {
    "advanced-event-mesh": {
      "uri": "https://<broker host>:<port>",
      "amqp_uri": "amqps://<broker host>:<port>"
    }
  },
  "vpn": "<vpn>"
}
```

To troubleshoot connection issues, set log level for component `com.sap.cds.messaging` to `DEBUG`.
Check [Operating CAP Java Applications → Observability](https://cap.cloud.sap/docs/java/operating-applications/observability) for how to maintain log levels.


### Broker Validation

Your app must be bound to an instance of service `SAP Integration Suite, advanced event mesh` with plan `aem-validation-service`.
Please see [Validation of VMR Provisioning](https://help.sap.com/docs/sap-integration-suite/advanced-event-mesh/validation-of-vmr-provisioning) for more information.


### Additional Configuration Options

Additional configuration options for the messaging service are:

 Property                                                            | Type      | Description                                                                                                                                           |
 |---------------------------------------------------------------------|-----------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| `cds.messaging.services.<key>.connection.properties.skipManagement` | `boolean` | If set to `true`, the plugin will not create a queue or subscription. This is useful if you want to manage these resources manually, default: `false` |
| `cds.messaging.services.<key>.connection.properties.subaccountId`   | `String`  | If set to a subaccount ID, the plugin will call the validation service with that given value, default: `null`                                         |


### Queue Access Control

The plugin creates queues via the SEMP v2 API. Attributes configured under `cds.messaging.services.<key>.queue.config` are passed to the broker and take precedence over the plugin defaults. The `queueName` is always set by the plugin.

By default, queues are created **without an owner** and with `permission: consume`. This means every client of the message VPN that its ACL profile allows to bind to the queue can consume the application's messages. The plugin logs a warning for each queue it creates without an `owner` and `permission: no-access`. Restrict access with:

- per-client ACL profiles on the broker that deny connecting to foreign queues by default (recommended in all cases), and
- an explicit queue owner with non-owner permission `no-access`:

```yaml
cds:
  messaging:
    services:
      messaging:
        kind: aem
        queue:
          config:
            owner: <client-username of the application's consumer>
            permission: no-access
```

`owner` must be the client-username the broker assigns to the application's AMQP connection, which is derived from the OAuth token according to the broker's OAuth profile. If it does not match, the application can no longer consume from its own queue. If a `deadMsgQueue` is configured, the dead message queue is created with the same `owner` and `permission`.

Queues that already exist are not modified. Apply the change on the broker, or delete the queue so it is recreated.


## Support, Feedback, Contributing

This project is open to feature requests/suggestions, bug reports etc. via [GitHub issues](https://github.com/cap-java/cds-feature-advanced-event-mesh/issues). Contribution and feedback are encouraged and always welcome. For more information about how to contribute, the project structure, as well as additional contribution information, see our [Contribution Guidelines](CONTRIBUTING.md).



## Security / Disclosure

If you find any bug that may be a security problem, please follow our instructions at [in our security policy](https://github.com/cap-java/cds-feature-advanced-event-mesh/security/policy) on how to report it. Please do not create GitHub issues for security-related doubts or problems.



## Code of Conduct

We as members, contributors, and leaders pledge to make participation in our community a harassment-free experience for everyone. By participating in this project, you agree to abide by its [Code of Conduct](https://github.com/cap-java/.github/blob/main/CODE_OF_CONDUCT.md) at all times.



## Licensing

Copyright 2025 SAP SE or an SAP affiliate company and cds-feature-advanced-event-mesh contributors. Please see our [LICENSE](LICENSE) for copyright and license information. Detailed information including third-party components and their licensing/copyright information is available [via the REUSE tool](https://api.reuse.software/info/github.com/cap-java/cds-feature-advanced-event-mesh).

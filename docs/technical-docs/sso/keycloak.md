---
sidebar_position: 4
title: Keycloak
---

# Keycloak

# Requirements

To integrate Pyplan with Keycloak it will be necessary to create a **SAML client** in the Keycloak realm that your users sign in to.

Keycloak rejects return URLs whose query string contains a reserved OAuth/OIDC parameter, such as `code`. For this reason, Keycloak integrations use URLs that carry the Pyplan company code **in the path** instead of in the `?code=` query parameter used by other identity providers:

| Field | Value |
|---|---|
| **Client ID (Entity ID)** | `https://[DNS_CLUSTER_INGRESS]/api/saml2/metadata/?code=[COMPANY_NAME]` |
| **Assertion Consumer Service (POST)** | `https://[DNS_CLUSTER_INGRESS]/api/saml2/acs/[COMPANY_NAME]/` |
| **Logout Service (POST)** | `https://[DNS_CLUSTER_INGRESS]/api/saml2/ls/post/[COMPANY_NAME]/` |
| **Logout Service (Redirect)** | `https://[DNS_CLUSTER_INGRESS]/api/saml2/ls/[COMPANY_NAME]/` |

The Client ID keeps the `?code=` form: Keycloak doesn't treat it as a return URL.

:::info
Pyplan must configure your company with these same URLs (see [Configure the Company in Pyplan](#configure-the-company-in-pyplan)). Let the Pyplan team know that your identity provider is Keycloak when you start the integration.
:::

# Instructions

## Download the Pyplan Metadata File

Download the service provider metadata for your company from:

```
https://[DNS_CLUSTER_INGRESS]/api/saml2/metadata_generator?company=[COMPANY_NAME]&url_style=path
```

:::warning
Keep the `url_style=path` parameter. Without it, the file contains the `?code=` URLs that Keycloak rejects.
:::

## Import the Client

In the Keycloak admin console, select your realm and go to **Clients → Import client**. Upload the metadata file as the **Resource file**: Keycloak fills in the **Client ID** from it. Optionally, enter `Pyplan` as the **Name**.

Leave **Client signature required** turned off and click **Save**.

![Import the Pyplan metadata file as a new client](../img/sso/keycloak-import-client.png)

## Review the Client Settings

The import configures the client from the metadata file. Check that the following values are set in the **Settings** tab.

**Access settings**: **Valid redirect URIs** contains the Assertion Consumer Service URL, with the company code in the path.

![Valid redirect URIs](../img/sso/keycloak-access-settings.png)

**SAML capabilities**: **Name ID format** is `email` and **Force POST binding** is on.

![SAML capabilities](../img/sso/keycloak-saml-capabilities.png)

**Signature and Encryption**: **Sign assertions** is on.

![Signature and Encryption](../img/sso/keycloak-signature-encryption.png)

:::info
The **Sign assertions** setting is mandatory.
:::

In the **Keys** tab, **Client signature required** is off. Pyplan doesn't sign its authentication requests.

![Client signature required](../img/sso/keycloak-keys.png)

In the **Advanced** tab, under **Fine Grain SAML Endpoint Configuration**, the Assertion Consumer Service and Logout Service URLs match the ones in the table at the beginning of this page.

![Fine Grain SAML Endpoint Configuration](../img/sso/keycloak-advanced-endpoints.png)

## Configure the Attribute Mappers

Go to the **Client scopes** tab of the client and open the dedicated scope (`[CLIENT_ID]-dedicated`). The import creates one mapper for each attribute that Pyplan requests: `email`, `givenName` and `surname`.

![Mappers created by the import](../img/sso/keycloak-mappers.png)

Open each mapper and set the following values:

| Mapper | User Attribute | SAML Attribute Name | SAML Attribute NameFormat |
|---|---|---|---|
| **email** | `email` | `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress` | `Unspecified` |
| **givenName** | `firstName` | `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/givenname` | `Unspecified` |
| **surname** | `lastName` | `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/surname` | `Unspecified` |

![email mapper](../img/sso/keycloak-mapper-email.png)

*Example: email mapper*

:::info
These are the attribute names of Pyplan's default attribute map. If your company uses a custom attribute map, use the names agreed with the Pyplan team instead.
:::

## Send the Identity Provider Metadata to Pyplan

Go to **Realm settings → General → Endpoints** and copy the **SAML 2.0 Identity Provider Metadata** link. Send that URL, or the XML file it returns, to the Pyplan team.

```
https://[KEYCLOAK_HOST]/realms/[REALM]/protocol/saml/descriptor
```

![SAML 2.0 Identity Provider Metadata](../img/sso/keycloak-realm-endpoints.png)

## Configure the Company in Pyplan

This step is done by the Pyplan team, or by the administrator of a self-hosted installation. Add the **SAML Configuration** preference to the company, as described in [Security Options](/user-guide/security-options#single-sign-on-sso-with-saml), with the following definition:

```json
{
  "groups": ["Creator"],
  "definition": {
    "service": {
      "sp": {
        "idp": {
          "https://[KEYCLOAK_HOST]/realms/[REALM]": {
            "single_sign_on_service": {
              "urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST": "https://[KEYCLOAK_HOST]/realms/[REALM]/protocol/saml",
              "urn:oasis:names:tc:SAML:2.0:bindings:HTTP-Redirect": "https://[KEYCLOAK_HOST]/realms/[REALM]/protocol/saml"
            },
            "single_logout_service": {
              "urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST": "https://[KEYCLOAK_HOST]/realms/[REALM]/protocol/saml",
              "urn:oasis:names:tc:SAML:2.0:bindings:HTTP-Redirect": "https://[KEYCLOAK_HOST]/realms/[REALM]/protocol/saml"
            }
          }
        },
        "name": "[COMPANY_NAME]",
        "endpoints": {
          "assertion_consumer_service": [
            [
              "https://[DNS_CLUSTER_INGRESS]/api/saml2/acs/[COMPANY_NAME]/",
              "urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST"
            ]
          ],
          "single_logout_service": [
            [
              "https://[DNS_CLUSTER_INGRESS]/api/saml2/ls/[COMPANY_NAME]/",
              "urn:oasis:names:tc:SAML:2.0:bindings:HTTP-Redirect"
            ],
            [
              "https://[DNS_CLUSTER_INGRESS]/api/saml2/ls/post/[COMPANY_NAME]/",
              "urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST"
            ]
          ]
        },
        "force_authn": false,
        "allow_unsolicited": true,
        "name_id_format": ["urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress"],
        "name_id_policy_format": "urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress",
        "name_id_format_allow_create": true,
        "required_attributes": ["email"],
        "want_response_signed": false,
        "want_assertions_signed": true
      }
    },
    "entityid": "https://[DNS_CLUSTER_INGRESS]/api/saml2/metadata/?code=[COMPANY_NAME]",
    "metadata": {
      "remote": [
        {
          "url": "https://[KEYCLOAK_HOST]/realms/[REALM]/protocol/saml/descriptor"
        }
      ]
    },
    "xmlsec_binary": "/usr/bin/xmlsec1",
    "attribute_map_dir": "/data/configs/attributemaps",
    "allow_unknown_attributes": false
  },
  "departments": ["pyplan-default"],
  "main_department": "pyplan-default"
}
```

What differs from other identity providers:

- **endpoints**: the Assertion Consumer Service and Logout Service URLs carry the company code in the path, and they must match the ones in the table at the beginning of this page, trailing `/` included. Pyplan sends this Assertion Consumer Service URL in each sign-in request, and Keycloak compares it with **Valid redirect URIs**.
- **entityid**: keeps the `?code=` form, the same as the Client ID in Keycloak.
- **idp**: the key is the realm issuer, `https://[KEYCLOAK_HOST]/realms/[REALM]`, the `entityID` of the identity provider metadata.
- **metadata**: the **SAML 2.0 Identity Provider Metadata** URL of the realm, or the XML file the customer sent.
- **want_assertions_signed**: `true`, which requires **Sign assertions** in the client.

:::warning
A configuration copied from another company keeps the `?code=` URLs in `endpoints`, and Keycloak rejects them. Replace them with the path URLs.
:::

Set `groups`, `departments` and `main_department` as for any other company. If the company has a custom attribute map, `attribute_map_dir` points to its directory instead, and the Keycloak mappers use the attribute names of that map.

## Test the Sign-in

Once Pyplan has configured your company, open `https://[DNS_CLUSTER_INGRESS]/saml/[COMPANY_NAME]`. Pyplan redirects you to the Keycloak sign-in page of your realm and, after you sign in, back to Pyplan.

![Keycloak sign-in page](../img/sso/keycloak-login.png)

# Troubleshooting

**Keycloak shows "Invalid redirect uri"** and its log contains `Redirect URI rejected: contains forbidden OIDC parameter 'code'`: the URLs still use `?code=`. Check that the metadata file was downloaded with `url_style=path` and that the `endpoints` of the company's **SAML Configuration** use the path URLs (see [Configure the Company in Pyplan](#configure-the-company-in-pyplan)).

**Keycloak shows "Invalid redirect uri" without that log message**: the Assertion Consumer Service URL in **Valid redirect URIs** doesn't match the one Pyplan sends. Check the host, the company code and the trailing `/`.

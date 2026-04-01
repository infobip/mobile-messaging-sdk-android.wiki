### Required structure of JsonWebToken (JWT)
The JWT supplied to the Mobile Messaging SDK call is for user data authorization verified both before making the request and also on the server side.
For retrieving the inbox with external person ID it is only verified on the server. The required claims and headers for verification are listed in the following table:


| Header / Claim          | Description                                                                                                                                                                                                                                      |
|-------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| kid (Header)            | A standard header that identifies the ID of the secret key used to securely sign the token. The value of this header should be equal to the "secret key id" from the Infobip web interface. Details are provided in the “Example” section below. |
| typ (Claim)             | A non-standard claim used by the software to verify the type of token. This value should always be "Bearer".                                                                                                                                     |
| sub (Claim)             | A standard claim that identifies the person for whom this token was issued. The value of this claim must match the external person ID of the user.                                                                                               |
| infobip-api-key (Claim) | A custom claim. This value should be identical to the "Application Code" found on the [App Profile configuration page](https://portal.infobip.com/apps/mam/profiles)                                                                             |
| iat (Claim)             | [A standard claim](https://datatracker.ietf.org/doc/html/rfc7519#section-4.1.6). This claim is mandatory.                                                                                                                                        |
| exp (Claim)             | [A standard claim](https://datatracker.ietf.org/doc/html/rfc7519#section-4.1.4). This claim is mandatory.                                                                                                                                        |
| jti (Claim)             | [A standard claim](https://datatracker.ietf.org/doc/html/rfc7519#section-4.1.7). This claim is mandatory.                                                                                                                                        |

### Example
JWTs can be generated in multiple ways using different tools. Below are minimal code samples that show how to include the claims and headers verified by the Infobip system. Several parameters used in the following examples are described here:

- The `applicationCode` parameter is located at the top of Application Profile configuration. It is visible and can be copied using the icon button:
<center><img src="images/ApplicationCodeCopyAction.png" alt="Application code - copy action"></center>

- The `keyId` and `secretKeyHex` parameters can be obtained by using the copy icon in the **_JWT private keys_** section of the App Profile page:
<center><img src="images/SecretKeyCopyAction.png" alt="Secret key - copy action"></center>

- The `externalPersonId` parameter uniquely identifies the person in Customer Profiles (formerly CDP). This should be known by your backend before the token is generated.

#### Java Example
The Java example below uses the `nimbus-jose-jwt` dependency. Java 17 or later is required due to the use of the `HexFormat` class.

```java
import com.nimbusds.jose.JOSEObjectType;
import com.nimbusds.jose.JWSAlgorithm;
import com.nimbusds.jose.JWSHeader;
import com.nimbusds.jose.crypto.MACSigner;
import com.nimbusds.jwt.JWTClaimsSet;
import com.nimbusds.jwt.SignedJWT;
 
import java.time.Instant;
import java.util.Date;
import java.util.HexFormat;
import java.util.UUID;
 
public class JwtComposer {
    public String generateSignedJwt(String keyId, String secretKeyHex, String applicationCode, String externalPersonId) throws Exception {
        // simple example how JWT issuing process could look like:
        MACSigner personalizationTokenSigner = new MACSigner(HexFormat.of().parseHex(secretKeyHex));
        JWTClaimsSet claimsSet = new JWTClaimsSet.Builder()
                .claim("typ", "Bearer")                                     // Mandatory. Type of the token
                .jwtID(UUID.randomUUID().toString())                        // Mandatory. Unique ID of this token
                .subject(externalPersonId)                                  // Mandatory. External Person Id identifying the person in Customer Profiles (formerly CDP)
                .issuer(applicationCode)                                    // Mandatory. Identifier of the issuer. Value is specific to the customer
                .issueTime(new Date())                                      // Mandatory. When this token was issued
                .expirationTime(Date.from(Instant.now().plusMillis(15000))) // Mandatory. When this token should be invalidated
                .claim("infobip-api-key", applicationCode)                  // Mandatory. Custom claim identifying the application, signing the JWT
                .build();
        JWSHeader jwsHeader = new JWSHeader.Builder(JWSAlgorithm.HS256).type(JOSEObjectType.JWT).keyID(keyId).build();
        SignedJWT personalizedToken = new SignedJWT(jwsHeader, claimsSet);
        personalizedToken.sign(personalizationTokenSigner);
        return personalizedToken.serialize();
    }
}
```

#### Node.js Example
The Node.js example uses `jsonwebtoken` and `uuid` libraries. The `uuid` library is used solely to generate a unique JWT ID.

```javascript
const jwt = require('jsonwebtoken');
const uuid = require('uuid');
 
function generateSignedJWT(keyid, secretKeyHex, applicationCode, externalPersonId) {
    const timestamp = Math.floor(new Date().getTime()/1000);
    const payload = {
        typ: 'Bearer',                     // Mandatory. Type of the token
        jti: uuid.v4(),                    // Mandatory. Unique ID of this token
        sub: externalPersonId,             // Mandatory. External Person Id identifying the person in Customer Profiles (formerly CDP)
        iss: applicationCode,              // Mandatory. Identifier of the issuer. Value is specific to the customer
        iat: timestamp,                    // Mandatory. When this token was issued
        exp: timestamp + 15,               // Mandatory. When this token should be invalidated
        'infobip-api-key': applicationCode // Mandatory. Custom claim identifying the application, signing the JWT
    };
    return jwt.sign(payload, Buffer.from(secretKeyHex, 'hex'), { keyid });
}
```
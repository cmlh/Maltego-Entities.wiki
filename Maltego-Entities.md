# Custom Entities

## hibp.v2.Password
The `hibp.Password` entity represents a plaintext password submitted to ["_Pwned Passwords_"](https://haveibeenpwned.com/api/v2/#PwnedPasswords).

This design pattern is based on the expectation that end users will attempt to submit a value which is not related to a password, such as the value of all selected [`maltego.Phrase`](https://docs.paterva.com/en/entity-guide/standard_entities/personal/Phrase/) entities on their [Maltego] graph.  However the `hibp.Password` entity inherits from the [`maltego.Phrase`](https://docs.paterva.com/en/entity-guide/standard_entities/personal/Phrase/) parent entity.

## "Dead End"

Paterva refer to "_[dead end](https://docs.paterva.com/en/developer-portal/custom-entities/)_" entities as those "_[which do not have any transforms that can be run on them](https://docs.paterva.com/en/developer-portal/custom-entities/)_"

Their purpose is to enhance link analysis rather then transformation.

### cmlh.LinkAnalysis
The `cmlh.LinkAnalysis` entity is intended to enhance link analysis within Maltego through the implementation of a different colored `Bookmark`.

### cmlh.Error
The `cmlh.Error` entity represents an adverse HTTP Status returned by the upstream API and inherits from the `cmlh.LinkAnalysis` parent entity.

### hibp.v2.DataClass
The `hibp.v2.DataClass` entity represents ["_an attribute of a record compromised in a breach_"](https://haveibeenpwned.com/api/v2/#AllDataClasses) and inherits from the `cmlh.LinkAnalysis` parent entity.

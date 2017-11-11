# Custom Entities

## cmlh.Error
The `cmlh.Error` entity represents an unrecoverable error.

| Display Name  | Short Description | Unique type name    | Inheritance | Icons                        |
| ------------- | ------------------| ------------------- | ----------- | ---------------------------- |
| _Error_ | _Error returned from upstream_ | `cmlh.error` | None        |  |

| Category |
| --- |
| _Have I Been Pwned_ |

| Name         | Type   | Required | Read Only | Display Name  | Description                                   | Default Value | Sample Value|
| ------------ | ------ | -------- | --------- | ------------- | --------------------------------------------- | -------------- | ----------- |
| `error` | `String` | `Checked`  | `Unchecked` | _Message_ | _Upstream Error Message_ | _Error_ | _No Matching Records_ |
| `url` | `String` | `Unchecked` | `Unchecked` | _URL_ | _Upstream URL_ | _http://www.iana.org/assignments/http-status-codes/http-status-codes.xhtml_ | _http://www.iana.org/assignments/http-status-codes/http-status-codes.xhtml_ |
| `statuscode` | `String` | `Unchecked`  | `Unchecked` | _Status Code_ | _HTTP Status Code_ | _404_ | _404_ |
| `statusdescription` | `String` | `Unchecked`  | `Unchecked` | _Status Description_ | _HTTP Status Description_ | _Not Found_ | _Not Found_ |

| Plural Display Name | Palette item |
| ------------------- | ------------ |
| _Errors_     | `Unchecked`  |

## hibp.v2.Password
The `hibp.Password` entity represents a plaintext password submitted to ["_Pwned Passwords_"](https://haveibeenpwned.com/api/v2/#PwnedPasswords).

This design pattern is based on the expectation that end users will attempt to submit a value which is not related to a password, such as the value of all selected [`maltego.Phrase`](https://docs.paterva.com/en/entity-guide/standard_entities/personal/Phrase/) entities on their [Maltego] graph.  However the `hibp.Password` entity inherits from the [`maltego.Phrase`](https://docs.paterva.com/en/entity-guide/standard_entities/personal/Phrase/) parent entity.

| Display Name  | Short Description | Unique type name    | Inheritance | Icons                        |
| ------------- | ------------------| ------------------- | ----------- | ---------------------------- |
| _Password_ | _Password_ | `hibp.v2.Password` | `maltego.Phrase` | `Technology` -> `Password` |

| Category |
| --- |
| _Have I Been Pwned?_ |

| Name         | Type   | Required | Read Only | Display Name  | Description                                   | Default Value | Sample Value|
| ------------ | ------ | -------- | --------- | ------------- | --------------------------------------------- | -------------- | ----------- |
| `password` | `String` | `Checked`  | `Unchecked` | _Password_ | _Plaintext Password_ | _Password_ | _Password_ |
| `sha1` | `String` | `Checked`  | `Unchecked` | _SHA-1_ | _SHA-1 Hash_ | _8BE3C943B1609FFFBFC51AAD666D0A04ADF83C9D_ | _8BE3C943B1609FFFBFC51AAD666D0A04ADF83C9D_ |

| Plural Display Name | Palette item |
| ------------------- | ------------ |
| _Passwords_     | `Checked`  |

## "Dead End"

Paterva refer to "_[dead end](https://docs.paterva.com/en/developer-portal/custom-entities/)_" entities as those "_[which do not have any transforms that can be run on them](https://docs.paterva.com/en/developer-portal/custom-entities/)_"

Their purpose is to enhance link analysis rather then undergo transformation.

### cmlh.Node
The `cmlh.Node` entity is intended to enhance link analysis within Maltego through the implementation of a different colored `Bookmark`.

| Display Name  | Short Description | Unique type name    | Inheritance | Icons                        |
| ------------- | ------------------| ------------------- | ----------- | ---------------------------- |
| _Node_ | _Connection between nodes_ | `cmlh.Node` | None        | `Viewlets` -> `MaltegoGraph` |

| Category |
| --- |
| _Link Analysis_ |

| Name         | Type   | Required | Read Only | Display Name  | Description                                   | Default Value | Sample Value|
| ------------ | ------ | -------- | --------- | ------------- | --------------------------------------------- | -------------- | ----------- |
| `node` | `String` | `Checked`  | `Unchecked` | _Node_ | _Connection between nodes_ | _True_ | _False_       |

| Plural Display Name | Palette item |
| ------------------- | ------------ |
| _Nodes_     | `Unchecked`  |

## hibp.Error
The `hibp.Error` entity represents an adverse HTTP Status returned by the upstream "Have I Been Pwned?" API.

| Display Name  | Short Description | Unique type name    | Inheritance | Icons                        |
| ------------- | ------------------| ------------------- | ----------- | ---------------------------- |
| _Error_ | _Error returned from upstream_ | `cmlh.error` | None        |  |

### hibp.v2.DataClass
The `hibp.v2.DataClass` entity represents ["_an attribute of a record compromised in a breach_"](https://haveibeenpwned.com/api/v2/#AllDataClasses).

| Display Name  | Short Description | Unique type name  | Inheritance | Icons                    |
| ------------- | ------------------| ----------------- | ----------- | ------------------------ |
| _Data Class_  | _An attribute of a record compromised in a breach_ | `hibp.v2.DataClass` | None |  |

| Category |
| --- |
| _Have I Been Pwned?_ |

| Name         | Type   | Required | Read Only | Display Name  | Description                                   | Default Value | Sample Value|
| ------------ | ------ | -------- | --------- | ------------- | --------------------------------------------- | -------------- | ----------- |
| `dataclass` | `String` | `Checked`  | `Unchecked` | _Data Class_ | _An attribute of a record compromised in a breach_ | _Passwords_ | _Dates of birth_ |

| Plural Display Name | Palette item |
| ------------------- | ------------ |
| _Data Classes_      | `Unchecked`  |

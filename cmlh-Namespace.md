# Custom Entities

## cmlh.Error
The `cmlh.Error` entity represents an unrecoverable error.

| Display Name  | Short Description | Unique type name | Inheritance | Icons |
| ------------- | ------------------| ---------------- | ----------- | ----- |
| _Error_ | _Upstream Error Message_ | `cmlh.error` | None |  |

| Category |
| --- |
| _cmlh_ |

| Name         | Type   | Required | Read Only | Display Name  | Description                                   | Default Value | Sample Value|
| ------------ | ------ | -------- | --------- | ------------- | --------------------------------------------- | -------------- | ----------- |
| `error` | `String` | `Checked`  | `Unchecked` | _Message_ | _Upstream Error Message_ | _Error_ | _No Matching Records_ |
| `url` | `String` | `Unchecked` | `Unchecked` | _URL_ | _Upstream URL_ | _http://www.iana.org/assignments/http-status-codes/http-status-codes.xhtml_ | _http://www.iana.org/assignments/http-status-codes/http-status-codes.xhtml_ |
| `statuscode` | `String` | `Unchecked`  | `Unchecked` | _Status Code_ | _HTTP Status Code_ | _404_ | _404_ |
| `statusdescription` | `String` | `Unchecked`  | `Unchecked` | _Status Description_ | _HTTP Status Description_ | _Not Found_ | _Not Found_ |

| Plural Display Name | Palette item |
| ------------------- | ------------ |
| _Errors_     | `Unchecked`  |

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
| _cmlh_ |

| Name         | Type   | Required | Read Only | Display Name  | Description                                   | Default Value | Sample Value|
| ------------ | ------ | -------- | --------- | ------------- | --------------------------------------------- | -------------- | ----------- |
| `node` | `String` | `Checked`  | `Unchecked` | _Node_ | _Connection between nodes_ | _True_ | _False_       |

| Plural Display Name | Palette item |
| ------------------- | ------------ |
| _Nodes_     | `Unchecked`  |



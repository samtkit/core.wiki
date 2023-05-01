# Using The SAMT Wrapper

We recommend using our official [SAMT Template](https://github.com/samtkit/template) to get started.

# Modeling Concepts

When getting started with SAMT, it's important to understand and embrace the core concepts which differenciate it from alternatives like OpenAPI or Protobuf.

At the core of SAMT is the separation of business requirements (using records and services) and technologies (using providers and consumers).

<details>
  <summary>SAMT Language</summary>

  SAMT uses a custom Domain-Specific-Language to describe it's model.
  We believe a new language is best learned by examples, which are added below every description text.
  In the core, it's quite similar to `Kotlin` and other popular programming languages.
</details>

<details>
  <summary>Known Types</summary>

  The following types can be used within SAMT:

  - `Int`: 32-bit whole number, signed
  - `Long`: 64-bit whole number, signed
  - `Float`: 32-bit floating point number, signed
  - `Double`: 64-bit floating point number, signed
  - `Decimal`: Arbitrary precision number, fixed amount of digits before and after decimal point
  - `Boolean`: Can be true or false
  - `String`: UTF-8 encoded text
  - `Bytes`: Arbitrary byte buffer
  - `Date`: Timezone-agnostic date value
  - `DateTime`: UTC timestamp, millisecond precision
  - `Duration`: Time duration, millisecond precision
  - `List<T>`: A list of elements
  - `List<K, V>`: A map of key-value entries

  Every type can be suffixed with a `?` to denote that it's optional.
  For example, `Int?` can be a valid integer or `null` at runtime, meaning no value.
</details>

<details>
  <summary>Constraints</summary>
  The following types can be used within SAMT:

  - `Range`: limit number to min and max values
  - `Size`: limit string, list or map to min and max size, where string size is defined as the number of unicode codepoints in a string
  - `Value`: limit string, number or boolean to specific value
  - `Pattern`: limit string to match regular expression

  These constraints can be added to any type to denote business requirements.
  The following code snippet shows some examples on how such constraints would be used:

  ```samt
  record ConstraintExample {
    // must not be empty and at most 100 characters long
    name: String (size(1..100))

    // must only contain lower-case letters 
    identifier: String (pattern("[a-z]+"))

    // If only one constraint is provided, the name can be omitted
    identifier2: String ("[a-z]+")

    // A 32-bit number which must be positive
    positiveNumber: Int (range(0..*))
  }
  ```
</details>

<details>
  <summary>Records</summary>

  A record is a custom data type which consists of different fields:
  ```samt
  record Email {
    from: String
    to: String
    cc: String?
    header: String (1..100)
    content: String (1..*)
    attachments: List<EmailAttachment>
  }

  record EmailAttachment {
    filename: String (size(1..256), pattern("[a-zA-Z]*"))
    content: Binary
  }
  ```
</details>

<details>
  <summary>Services & Operations</summary>

  A service is a group of operations, where every operation is something callable:
  ```samt
  record Email { /* ... */ }

  service EmailService {
    // One-Way operation: fire and forget, don't wait
    oneway send(email: Email)

    // Regular operation: wait blocking for response
    sendBlocking(email: Email): Boolean

    // Async operation: wait for response asynchronously
    async sendMany(emails: List<Email>): Boolean
  }
  ```
</details>

<details>
  <summary>Annotations (API-Documentation)</summary>

  Annotations can be added in most places to add additional metadata:
  ```samt
  @Description("
    A very important business email with a great description 
  ")
  record Email { /* ... */ }

  @Description("
    A service to send important emails
  ")
  service EmailService {
    // One-Way operation: fire and forget, don't wait
    oneway send(email: Email)

    // Regular operation: wait blocking for response
    sendBlocking(email: Email): Boolean

    // Async operation: wait for response asynchronously
    async sendMany(emails: List<Email>): Boolean
  }
  ```
</details>
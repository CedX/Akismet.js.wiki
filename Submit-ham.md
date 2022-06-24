This call is intended for the submission of false positives - items that were incorrectly classified as spam by Akismet.
It takes identical arguments as [comment check](Comment-check) and [submit spam](Submit-spam).

```javascript
Client.submitHam(comment: Comment): Promise<void>
```

Remember that, as explained in the [submit spam](Submit-spam) documentation, you should ensure
that any values you're passing here match up with the original and corresponding [comment check](Comment-check) call.

See the [Akismet API documentation](https://akismet.com/development/api/#submit-ham) for more information.

## Parameters

### **comment**: Comment
The user's `Comment` to be submitted, incorrectly classified as spam.

> Ideally, it should be the same object as the one passed to the original [comment check](Comment-check) API call.

## Return value
A `Promise` that resolves when the given `Comment` has been submitted.

The promise rejects with an `Error` when an issue occurs.
The error `message` usually includes some debug information, provided by the `X-akismet-debug-help` HTTP header,
about what exactly was invalid about the call.

It can also rejects with a custom error code and message (respectively provided by the `X-akismet-alert-code` and `X-akismet-alert-msg` headers). See [Response Error Codes](https://akismet.com/development/api/#error-codes) for more information.

## Example

```javascript
import console from "node:console";
import {Blog, Client} from "@cedx/akismet";

try {
  const blog = new Blog({url: "https://www.yourblog.com"});
  const client = new Client("123YourAPIKey", blog);

  const isValid = await client.verifyKey();
  console.log(isValid ? "The API key is valid." : "The API key is invalid.");
}

catch (error) {
  console.log(`An error occurred: ${error}`);
}
```
# slip-jet

A NATS JetStream package for SLIP.

## Summary

This SLIP package makes use of the NATS JetStream Simplified Client
API described at
https://github.com/nats-io/nats.go/blob/main/jetstream/README.md#jetstream-simplified-client
or https://pkg.go.dev/github.com/nats-io/nats.go/jetstream. The
JetStream API is object based and this package uses Flavors to
implement an object based API for SLIP that closely follows the
JetStream API.


--------
Notes

- connect tests
 - set up accounts
  - start server with multiple accounts
   - might need to set no_auth_user
 - test cases
  - token
  - plain (user & password)
  - bcrypted username/password
  - TLS cert
  - nkey
  - jwt


- should managers be included in the objects so the api is more friendly?
 - need a struct for each and not just the current assignment to Any
  - methods
   - :update
   - :client
   - :delete

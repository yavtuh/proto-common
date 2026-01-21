# Proto Common

Shared protobuf definitions for all microservices in the platform. This repository is the single source of truth for gRPC API contracts.

## Why a separate repo?

Keeping proto files in a dedicated repository makes it easier to:
- Version API changes independently from service implementations
- Share contracts between services without circular dependencies
- Generate client code for different languages if needed

## Structure

```
api/
├── auth_v1/
│   └── auth.proto         # Authentication API
├── session_v1/
│   └── session.proto      # Session management API
└── notification_v1/
    └── notification.proto # Notification API
```

## Services

### AuthV1

User authentication and registration:
- Login / Register / Logout
- Token verification and refresh
- Password reset flow
- Email verification

### SessionV1

Session management:
- Get session details
- List user sessions
- Expire sessions (single or all)

### NotificationV1

Notification delivery (emails, push notifications, etc.)

## Usage

Add this module as a dependency in your Go service:

```bash
go get github.com/yavtuh/proto-common
```

Then import the generated packages:

```go
import (
    authpb "github.com/yavtuh/proto-common/api/auth_v1"
    sessionpb "github.com/yavtuh/proto-common/api/session_v1"
)
```

## Generating code

Each service that uses these protos has its own `make generate` target that pulls from this repository and generates Go code locally. Check the individual service Makefiles for details.

## Making changes

1. Update the `.proto` files
2. Bump the module version in `go.mod`
3. Tag a new release
4. Update the dependency in consuming services

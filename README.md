# Amplify Auth

A React application providing cloud-based user authentication and identity management through **AWS Amplify and Amazon Cognito**.

The application integrates managed AWS authentication services with a React frontend, delegating user registration, authentication and session management to Amazon Cognito.

## Features

- User registration and authentication
- Email verification
- Password recovery
- Authentication session management
- Protected application content
- User sign-out
- AWS-managed identity infrastructure

## Architecture

```text
React Application
        │
        ▼
AWS Amplify SDK
        │
        ▼
Amazon Cognito
        │
        ▼
User Pool
```

The frontend uses the AWS Amplify Authenticator component to manage authentication flows and display protected content based on the user's authentication state.

## Technology Stack

| Technology | Purpose |
|---|---|
| React | Frontend application |
| JavaScript | Application logic |
| AWS Amplify | Cloud service integration |
| Amazon Cognito | Authentication and identity management |
| Amplify UI | Authentication components |
| AWS CloudFormation | Infrastructure provisioning |

## Project Structure

```text
.
├── amplify/
│   └── backend/
│       └── auth/
├── public/
├── src/
│   ├── App.js
│   ├── aws-exports.js
│   └── index.js
└── package.json
```

## Getting Started

### Prerequisites

- Node.js
- npm
- AWS account
- AWS Amplify CLI

### Installation

Clone the repository:

```bash
git clone https://github.com/fabiomangano/amplify-react-graphql.git
cd amplify-react-graphql
```

Install the dependencies:

```bash
npm install
```

### AWS Configuration

Configure the Amplify CLI:

```bash
amplify configure
```

Associate the application with an Amplify environment in your AWS account and verify the backend configuration.

Provision the configured AWS resources:

```bash
amplify push
```

Ensure that `src/aws-exports.js` references the provisioned authentication infrastructure.

### Run the Application

```bash
npm start
```

Access the application at:

http://localhost:3000

## Authentication Flow

1. The user registers or signs in through the Amplify Authenticator.
2. Amazon Cognito validates the user's credentials.
3. AWS Amplify manages the authentication session.
4. The application renders protected content.
5. The user can terminate the session by signing out.

## Testing

```bash
npm test
```

## Production Build

```bash
npm run build
```

The production build is generated in the `build/` directory.

## Infrastructure Cleanup

To remove the associated Amplify backend infrastructure:

```bash
amplify delete
```

Review the resources before confirming deletion.

## Compatibility

The project uses AWS Amplify Gen 1, Amplify JavaScript v5 and Create React App.

## Author

**Fabio Mangano**

[GitHub](https://github.com/fabiomangano)

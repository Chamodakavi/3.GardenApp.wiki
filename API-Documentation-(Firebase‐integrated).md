
# Overview

FarmOwn is primarily powered by Firebase (BaaS), which means most of the data operations are handled via Firebase SDKs on the client side. However, the logical API interactions can be abstracted like REST-style endpoints for clarity.

# Firebase Auth APIs

## POST /signup
* - Description: Registers a new user using email/password.
* - Parameters: email, password, name


## POST /login
* - Description: Authenticates an existing user.
* - Parameters: email, password
* - Returns: User session

## GET /user
* - Description: Fetches currently logged-in user's profile.
* - Auth: Required

# Firestore Operations

## GET /guides
* - Description: Fetch list of plant growing guides
* - Returns: List of {title, category, steps[]}

## GET /marketplace
* - Description: Retrieve marketplace items (tools, seeds)
* - Returns: List of {name, price, category, sellerId}

## POST /marketplace
* - Description: Add a new marketplace item (only for sellers)
* - Body: {name, price, category, imageUrl}
* - Auth: Required

# Test Suite Overview

The test suite includes unit and integration tests for core functionalities. It uses Jest (React Native) or Flutter's test framework based on your stack.

# Suggested Test Cases

## Auth Tests:
* - User can sign up with valid email and password
* - Login fails with wrong credentials
* - Logged-in user persists across sessions

## Guide Module Tests:
* - Fetches guide list from Firestore
* - Renders all steps correctly in UI

## Marketplace Tests:
* - Fetches marketplace items
* - Filters products by category
* - Adds new item only when authenticated (mock auth)


## Future Enhancements

* - End-to-End (E2E) testing with Detox or Appium
* - Firebase emulator-based testing for real DB validation
* - Performance test simulations for data-heavy views

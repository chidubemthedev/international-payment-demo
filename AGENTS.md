# Monnify International Card Payment Demo

## Objective

Build a simple Next.js demo application that demonstrates how to integrate Monnify International Card Payments using the Secure 3D (3DS) iframe flow.

This project is intended as a reference implementation for merchants.

The emphasis should be on:

- readability
- simplicity
- good project structure
- reusable components
- modern React patterns

Do not over-engineer the application.

---

# Stack

Use:

- Next.js 15
- App Router
- TypeScript
- Tailwind CSS
- shadcn/ui
- React Hook Form
- Zod
- Native fetch API

Do not use Axios.

---

# Project Structure

```
app/
    api/
        authorize/
            route.ts
        charge/
            route.ts

    globals.css
    layout.tsx
    page.tsx

components/
    payment-form.tsx
    payment-result.tsx
    secure3d-frame.tsx
    status-badge.tsx

lib/
    constants.ts
    monnify.ts
    transaction-status.ts

types/
    monnify.ts

.env.local.example

README.md
```

---

# UI

The page should contain three cards.

## Card 1

Title

"International Card Payment"

Contains a payment form.

Fields

- Card Holder Name
- Card Number
- Expiry Month
- Expiry Year
- CVV
- Amount
- Currency

Use shadcn Form components.

The Pay button should display a loading spinner while processing.

---

## Card 2

Title

"Secure 3D Authentication"

Initially hidden.

Only appears when the Charge Card API responds with a 3DS authentication payload.

Contains a Secure3DFrame component.

---

## Card 3

Title

"Payment Result"

Initially hidden.

After authorization completes, display

- Status
- Message
- Transaction Reference

Use Badge components to display status.

---

# Payment Flow

When the user clicks Pay

↓

POST

/api/charge

↓

The backend calls the Monnify Charge Card API.

If authentication is NOT required

Display the result.

If Secure 3D is required

Render the Secure3DFrame component.

---

# Secure3DFrame Component

This component should encapsulate ALL iframe logic.

Props

```
interface Secure3DFrameProps {
    url: string
    md: string
    jwt: string
    paReq: string
    termUrl: string

    transactionReference: string

    onComplete: (
        transactionReference: string
    ) => void
}
```

The component should

- create a hidden form
- submit automatically
- render an iframe
- count iframe redirects

```
const EXPECTED_REDIRECT_COUNT = 6;
```

Once redirect count is reached

Call

```
onComplete(transactionReference)
```

The parent component should never know how redirect counting works.

---

# API Routes

## POST /api/charge

This route should be the only place that communicates with Monnify.

Return either

```
{
    requires3DS: false,
    result: ...
}
```

or

```
{
    requires3DS: true,

    transactionReference,
    url,
    md,
    jwt,
    paReq,
    termUrl
}
```

---

## POST /api/authorize

Receives

```
{
    transactionReference
}
```

Calls

Secure 3D Authorization

Returns

```
{
    status,
    message,
    transactionReference
}
```

---

# lib/transaction-status.ts

Move all transaction status helper functions here.

Include

- checkStatus
- isTransactionSuccessful
- isTransactionFailed
- isTransactionCancelled

Do not duplicate these functions elsewhere.

---

# lib/monnify.ts

Create a reusable Monnify client.

It should expose

```
chargeCard()

authorize3DS()
```

This file should contain all external API communication.

---

# types/monnify.ts

Create all request and response types.

Avoid using any.

---

# Styling

Use

- Card
- Badge
- Alert
- Input
- Label
- Button
- Skeleton

from shadcn/ui.

Use a centered layout.

Maximum width

```
max-w-3xl
```

Spacing should be generous.

---

# README

Include

- installation
- environment variables
- running locally
- project structure
- payment flow

Include a Mermaid sequence diagram.

---

# Environment Variables

Create

```
.env.local.example
```

```
MONNIFY_BASE_URL=
MONNIFY_API_KEY=
MONNIFY_SECRET_KEY=
MONNIFY_CONTRACT_CODE=
MONNIFY_COLLECTION_CHANNEL=
```

---

# Code Quality

- Strict TypeScript
- No eslint warnings
- No duplicated code
- No inline styles
- Prefer reusable components
- Prefer async/await
- Keep components under 200 lines where possible
- Add comments explaining the Secure3D iframe workaround

---

# Goal

The final project should be production-quality sample code that Monnify could publicly publish as an example integration for merchants.

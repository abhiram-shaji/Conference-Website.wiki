## **Payment Component**

The `Payment` component is a React functional component that handles the payment process for an event registration. It allows the user to input payment information, including card details, and displays a payment summary with event details, cost, and tax. The component also supports navigation to the previous and next steps in the payment flow.

---

### **Dependencies**
1. **React**: Core library for building user interfaces.
2. **Ant Design**:
   - `Button`: For the buttons used in the form, such as "Pay" and "Back".
3. **Custom Functions**:
   - `addToGoogleSheet`: A function that presumably adds payment details to a Google Sheet (not shown in full detail).
   - `packet`: Contains information about the event, such as its name and price.
   - **Props**:
     - `prev`: A function that navigates to the previous step (likely for a multi-step form).
     - `next`: A function that navigates to the next step (likely for a multi-step form).

---

### **Props**
The component receives the following props:
1. **`packet`**:
   - **Type**: `{ name: string; price: number }`
   - **Description**: Contains the event name and the total price for the event.

2. **`prev`**:
   - **Type**: `function`
   - **Description**: A function to navigate back to the previous step.

3. **`next`**:
   - **Type**: `function`
   - **Description**: A function to navigate to the next step.

---

### **State**
1. **`name`**:
   - **Type**: `string`
   - **Description**: Stores the cardholder's name input.
   
2. **`cardNum`**:
   - **Type**: `string`
   - **Description**: Stores the credit card number input.
   
3. **`cvv`**:
   - **Type**: `string`
   - **Description**: Stores the CVV number input.
   
4. **`expDate`**:
   - **Type**: `string`
   - **Description**: Stores the expiration date input for the card.

---

### **State Calculation**
1. **`tax`**:
   - **Type**: `number`
   - **Description**: Calculates a 10% tax on the event price.

2. **`total`**:
   - **Type**: `number`
   - **Description**: Calculates the total amount by adding the event price and tax.

---

### **Functions**

1. **`validateForm(e: React.FormEvent)`**:
   - **Purpose**: Validates the payment form inputs (cardholder's name, card number, CVV, and expiration date).
   - **Behavior**:
     - If any field is left empty, an alert is shown asking the user to fill all fields.
     - If the form is valid, the payment details are added to the Google Sheet via `addToGoogleSheet` and the `next()` function is called to proceed to the next step.

2. **`prev()`**:
   - **Purpose**: A function passed as a prop to navigate back to the previous step.

3. **`next()`**:
   - **Purpose**: A function passed as a prop to proceed to the next step.

---

### **Layout**

1. **Form Section**:
   - **Payment Method Selection**: Allows the user to select between credit card and PayPal using radio buttons. Images of different cards and PayPal are displayed.
   - **Input Fields**:
     - `Cardholder's Name`: A text input for the name on the card.
     - `Card Number`: A number input for the credit card number.
     - `Expiration Date (EXP)`: A number input for the expiration date.
     - `CVV`: A number input for the CVV.
   - **Buttons**:
     - "Back" button: Triggers the `prev()` function to go to the previous step.
     - "Pay" button: Submits the payment details and triggers the `validateForm` function.

2. **Payment Summary Section**:
   - Displays a summary of the payment details, including:
     - **Event Name**: The name of the event.
     - **Event Price**: The price of the event.
     - **Tax**: The calculated tax (10%).
     - **Total**: The total amount (price + tax).

---

### **Styling**
- **Tailwind CSS Classes**:
  - `bg-white p-4`: Applies padding and background color to the form container.
  - `text-headingColor`, `font-arizonia`: Custom styles for headings and text.
  - `bg-gray-100`, `text-gray-500`: Styling for the payment summary section.
  - `w-full`, `sm:w-auto`: Ensures the form and buttons are responsive on different screen sizes.

- **Ant Design Classes**:
  - Buttons from Ant Design are styled with Tailwind classes for consistency.

---

### **Usage Example**
To use the `Payment` component, you can include it in a parent component as follows:

```tsx
import React, { useState } from "react";
import Payment from "./Payment";

const App: React.FC = () => {
  const [packet] = useState({
    name: "Writing Workshop",
    price: 150.00,
  });

  const prevStep = () => {
    console.log("Going to previous step...");
  };

  const nextStep = () => {
    console.log("Going to next step...");
  };

  return (
    <div>
      <Payment packet={packet} prev={prevStep} next={nextStep} />
    </div>
  );
};

export default App;
```

---

### **Export**
The `Payment` component is exported as the default export, making it available for use in other parts of the application.

---

### **Summary of Key Features**
- **Payment Form**: Handles user input for payment details, including name, card number, expiration date, and CVV.
- **Tax Calculation**: Automatically calculates tax (10%) on the event price.
- **Event Payment Summary**: Displays a breakdown of the payment including the event name, price, tax, and total amount.
- **Next/Previous Navigation**: Allows for navigating between multiple steps in a multi-step form process.
- **Responsive Layout**: Designed to be responsive using Tailwind CSS classes.

This documentation ensures clarity on the functionality, layout, and integration of the `Payment` component in your application.
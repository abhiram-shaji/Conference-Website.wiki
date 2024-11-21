The `ReviewOrder` component is a modal that allows the user to review their selected events, view the total cost, and proceed with payment. It consists of multiple steps: reviewing the order, making the payment, and showing the payment status. The component manages the current step using React's state and provides a seamless transition between each stage.

---

### **Dependencies**
1. **React**: Core library for building user interfaces.
2. **Ant Design**:
   - **Button**: Used for interaction buttons such as "Cancel" and "Pay Now".
3. **Custom Components**:
   - `Payment`: Component for handling the payment process.
   - `Status`: Component to display the status after payment is completed.

---

### **Props**
The `ReviewOrder` component receives the following props:
1. **`titles`**:
   - **Type**: `string[]`
   - **Description**: An array of the titles of the selected events.
   
2. **`prices`**:
   - **Type**: `string[]`
   - **Description**: An array of prices corresponding to each selected event.
   
3. **`totalCost`**:
   - **Type**: `number`
   - **Description**: The total cost for all the selected events, including taxes or other charges.

4. **`onClose`**:
   - **Type**: `() => void`
   - **Description**: A function to close the modal.

---

### **State**
1. **`isPaying`**:
   - **Type**: `boolean`
   - **Description**: Controls whether the payment screen is active or not.
   
2. **`currentStep`**:
   - **Type**: `number`
   - **Description**: Tracks the current step of the modal: 
     - `0` for review, 
     - `1` for payment, 
     - `2` for status.

3. **`packet`**:
   - **Type**: `object`
   - **Description**: Contains the event name and price (total cost). Used as input for the `Payment` and `Status` components.

---

### **Functions**
1. **`handleNext`**:
   - **Purpose**: Moves to the status step after a successful payment.
   
2. **`handlePrev`**:
   - **Purpose**: Goes back to the review step from payment.
   
3. **`handlePay`**:
   - **Purpose**: Switches to the payment screen and hides the order review.

---

### **Layout and Structure**

1. **Order Review**:
   - Displays the selected events, their prices, and the total cost.
   - Provides "Cancel" and "Pay Now" buttons for user interaction.

2. **Payment**:
   - The `Payment` component is displayed when the user clicks "Pay Now". It handles the user's payment information.

3. **Payment Status**:
   - The `Status` component shows the payment confirmation after a successful transaction.

---

### **Styling**
- **Tailwind CSS**: 
  - Used for custom styling of buttons, containers, and layouts.
  - `fixed inset-0 bg-gray-900 bg-opacity-50` creates a full-screen overlay effect.
  - `p-6 rounded-lg shadow-lg` adds padding, rounded corners, and shadow to the modal content.

---

### **Usage Example**

```tsx
import React, { useState } from "react";
import ReviewOrder from "./components/ReviewOrder";

const App: React.FC = () => {
  const [titles] = useState(["Writing Workshop", "Storytelling Class"]);
  const [prices] = useState(["$50", "$30"]);
  const [totalCost] = useState(80);

  const onClose = () => {
    console.log("Modal closed or checkout completed!");
  };

  return (
    <div>
      <ReviewOrder
        titles={titles}
        prices={prices}
        totalCost={totalCost}
        onClose={onClose}
      />
    </div>
  );
};

export default App;
```

---

### **Export**
The `ReviewOrder` component is exported as the default export for use in other parts of the application.

---

### **Summary of Key Features**
- **Multi-step Flow**: Guides the user through reviewing the order, processing payment, and viewing the status.
- **Dynamic Payment Handling**: Displays the payment process and shows success or failure status.
- **Seamless Transitions**: Allows users to navigate between steps using `handleNext`, `handlePrev`, and `handlePay`.
- **Custom Styling**: Styled with Tailwind CSS for flexibility and responsiveness.

This documentation provides an overview of the `ReviewOrder` component’s functionality, structure, and usage in a React application.
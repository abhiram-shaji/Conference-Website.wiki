## **Register Component**

The `Register` component is a multi-step registration process for events, which includes event selection, payment processing, and a final status page. It uses Ant Design’s `Steps` component to visually represent the progress through each step and displays relevant information and forms for the user.

---

### **Dependencies**
1. **React**: Core library for building user interfaces.
2. **Ant Design**:
   - `Button`, `Col`, `Row`, `Steps`: For creating a responsive layout and steps navigation.
3. **React Router DOM**:
   - `Link`, `useLocation`: For handling URL-based navigation and accessing the current route.
4. **Custom Components**:
   - `Payment`: Handles payment details and submission.
   - `Status`: Displays the final status after registration is complete.
5. **Custom Functions**:
   - `getPacket`: A utility function for retrieving the event data based on the selected event.

---

### **Props**
This component does not directly accept any props but interacts with the `events` data array and other utility functions.

---

### **State**
1. **`current`**:
   - **Type**: `number`
   - **Description**: The current step index in the multi-step registration process (e.g., 0 for event selection, 1 for payment, 2 for status).
   
2. **`activeIndex`**:
   - **Type**: `number`
   - **Description**: The index of the currently selected event.
   
3. **`packet`**:
   - **Type**: `any`
   - **Description**: The object that holds event registration details, such as event name and price.
   
4. **`location`**:
   - **Type**: `object`
   - **Description**: The location object from `useLocation` hook, used to extract the selected event from the URL.

---

### **Functions**
1. **`prev`**:
   - **Purpose**: Decreases the `current` state to go back to the previous step in the registration process.

2. **`next`**:
   - **Purpose**: Increases the `current` state to proceed to the next step in the registration process.

3. **`handleDivClick(idx: number)`**:
   - **Purpose**: Sets the `activeIndex` when an event is clicked, allowing the user to select an event and proceed with the registration.

4. **`getPacket(item: any, idx: number)`**:
   - **Purpose**: A utility function that gets the details for a selected event, such as the event name and price, and sets them in the `packet` state.

---

### **Layout and Steps**
The component uses a multi-step process represented by the `Steps` component:
1. **Step 1 - Register**:
   - Displays the list of events (`RegisterComp`), which allows users to select an event and proceed to the next step.
   - Clicking on an event will set the event details in the `packet` state.
   
2. **Step 2 - Payment**:
   - Displays the `Payment` component, where the user can enter payment details.
   - Shows the total price, including the calculated tax, and allows the user to proceed with payment.

3. **Step 3 - Status**:
   - Displays the `Status` component, which shows a confirmation message after the payment process.

---

### **Rendering the Steps**
- **Event Selection** (`RegisterComp`):
  - The list of events is displayed in a grid format. When a user clicks on an event, it is marked as selected and its details are set in the `packet` state.
  - The selected event is highlighted with a scale and border effect.
  
- **Payment**:
  - The `Payment` component is displayed, which handles the user's payment details and calculates the total cost (price + tax).

- **Status**:
  - The `Status` component shows the final confirmation after the payment has been processed.

---

### **Ant Design Components Used**
1. **`Steps`**:
   - Represents the steps of the registration process. The current step is highlighted based on the `current` state.
   - Each step has an icon and title, which are displayed in a horizontal layout.

2. **`Button`**:
   - Used for the "Register All" and "Proceed to Payment" buttons in the registration step.
   - Styled with custom Tailwind CSS classes.

3. **`Col` and `Row`**:
   - These components are used for layout, allowing the events to be displayed in a responsive grid format.

4. **`Collapse`**:
   - Used in the `RegisterComp` component to display event details in a collapsible manner.

---

### **Styling**
- **Tailwind CSS**:
  - Tailwind utility classes are used extensively for layout (`grid`, `flex`, `px-6`, `py-3.5`, etc.) and for styling (`bg-headingColor`, `text-gray-600`, etc.).
  - `shadow-xl` and `border-2` classes are used to apply styling to the selected event.

---

### **Example Usage**
To use the `Register` component in your application:

```tsx
import React from "react";
import Register from "./components/Register";

const App: React.FC = () => {
  return (
    <div>
      <Register />
    </div>
  );
};

export default App;
```

---

### **Export**
The `Register` component is exported as the default export for easy integration into other parts of the application.

---

### **Summary of Key Features**
- **Multi-Step Registration**: Uses Ant Design's `Steps` component to guide users through event registration, payment, and status.
- **Event Selection**: Displays events in a grid, allowing the user to select an event and view its details.
- **Payment Handling**: Allows users to enter payment information, calculate the total price, and proceed with payment.
- **Responsive Layout**: Uses Tailwind CSS for a responsive design that adapts to various screen sizes.
- **Event Data**: Utilizes `getPacket` to manage and display event-specific information.

This documentation ensures clarity on the `Register` component’s structure, features, and usage, allowing it to be integrated and customized easily in any event registration system.
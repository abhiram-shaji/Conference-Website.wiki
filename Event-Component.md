The `Event` component is a React functional component that displays a list of events, divided into free and paid categories. It allows users to select events, view details, and manage their selections in a cart-like interface. The component also includes a floating total cost display and a review order modal for confirming selections.

---

### **Dependencies**
1. **React**: Core library for building user interfaces.
2. **Ant Design**:
   - `Button`: For event selection buttons.
   - `Col`, `Row`: Layout components for arranging event cards.
3. **Custom Hooks**:
   - `useEventCart`: Custom hook for managing event selection, cart, and payment actions.
   - `parseCost`: Helper function to parse the cost of events.
4. **Custom Components**:
   - `ReviewOrder`: A component for reviewing the cart and completing the order.
5. **Data**:
   - `eventData`: Data source containing details about the events (imported from `../../data/eventData`).

---

### **Props**
This component does not receive any props directly. It uses the `eventData` imported from the `eventData` file.

---

### **State and Functions**
The `Event` component relies on the `useEventCart` hook to manage state and handle actions such as selecting events, calculating the total cost, and opening/closing the review modal.

1. **State from `useEventCart`**:
   - `selectedEvents`: The list of events selected by the user.
   - `totalCost`: The total cost of selected events.
   - `toggleEventSelection`: Function to toggle the selection of an event.
   - `isEventSelected`: Function to check if an event is selected.
   - `selectedEventTitles`: List of titles for selected events.
   - `selectedEventPrices`: List of prices for selected events.
   - `isModalOpen`: Boolean indicating if the review modal is open.
   - `handlePay`: Function to open the review modal.
   - `closeModal`: Function to close the review modal.

2. **State for `subEmail`**:
   - `subEmail`: The email address entered for subscription (if applicable).

---

### **Key Features**

#### **1. Event Categorization (Free vs. Paid)**
- The events are separated into two categories: free and paid.
- **Free Events**: Events with the cost marked as "Free" are categorized separately.
- **Paid Events**: Events that have a price listed are categorized as paid.

#### **2. Event Cards**
Each event is displayed in a card format with the following details:
- **Image**: If available, a background image of the event is shown.
- **Details**: The card includes the event's title, date and time, location, presenter, editor, cost, and submission deadline (if applicable).
- **Buttons**: For paid events, a button allows users to add the event to the cart. The button color changes based on the selection state (green for unselected, red for selected).

#### **3. Expandable Event Descriptions**
Each event card includes a "Details" section, which can be expanded to reveal additional information about the event, such as a detailed description.

#### **4. Floating Total Cost with Review Button**
A floating button at the bottom of the screen displays the total cost of selected events. Clicking on this button opens the review modal to confirm the selection.

#### **5. Review Order Modal**
- When the user clicks the "Review Details" button, the `ReviewOrder` component is rendered, showing the titles, prices, and total cost of the selected events.
- The user can close the modal by invoking the `closeModal` function.

---

### **Helper Function**

#### **`parseCost(cost: string): { isFree: boolean; prices: string[] }`**
- **Purpose**: Parses the cost of an event to determine if it is free or paid, and extracts the prices if applicable.
- **Returns**: An object containing:
  - `isFree`: A boolean indicating if the event is free.
  - `prices`: An array of price strings if the event is paid.

---

### **Event Card Rendering (`renderEventCard`)**
The function `renderEventCard` is used to render each individual event card. It takes the following parameters:
- `event`: The event data object.
- `index`: The index of the event in the array.
  
Each card includes:
- An image (if available) of the event.
- Details such as title, date, time, location, presenter, editor, cost, and submission deadline.
- Buttons for selecting/deselecting the event based on its cost.

---

### **Layout**
The layout is structured with:
- **Free Events Section**: A grid that displays free events.
- **Paid Events Section**: A grid that displays paid events.
- The grid uses Tailwind CSS for responsiveness (`grid-cols-1`, `sm:grid-cols-2`, `md:grid-cols-3`), ensuring the events are displayed in a responsive manner across different screen sizes.

---

### **Example Usage**
To use the `Event` component, you can include it in your app as follows:

```tsx
import React from "react";
import Event from "./components/Event";

const App: React.FC = () => {
  return (
    <div>
      <Event />
    </div>
  );
};

export default App;
```

---

### **Export**
The `Event` component is exported as the default export, making it available for use in other parts of the application.

---

### **Summary of Key Features**
- **Categorized Events**: Separate display for free and paid events.
- **Dynamic Event Cards**: Displays event details, images, and selectable buttons for paid events.
- **Expandable Descriptions**: Shows detailed descriptions of the events.
- **Floating Total Cost**: Displays the total cost of selected events in a floating button.
- **Review Order**: Allows users to review their selected events and total cost in a modal.

This documentation ensures clarity on how the `Event` component functions, how it is structured, and how it integrates with the `useEventCart` hook to manage user selections and the event cart.
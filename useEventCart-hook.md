## **`useEventCart` Hook**

The `useEventCart` hook is a custom React hook for managing an event cart. It handles the selection and deselection of events, calculates the total cost, manages modal visibility for payment, and provides helper functions to work with event data.

### **Dependencies**
- `useState`: Manages the state of selected events and modal visibility.
- `useMemo`: Optimizes performance by memoizing the calculation of total cost.
- `EventType`: A TypeScript type defining the structure of an event, imported from `../data/eventData`.

---

### **Exported Helper Function**

#### **`parseCost(cost: string): { isFree: boolean; prices: string[] }`**
Parses the cost of an event.
- **Parameters**:
  - `cost` (string): The cost string of an event, e.g., `"Free"` or `"$32.00, $52.00"`.
- **Returns**:
  - An object:
    - `isFree` (boolean): Indicates whether the event is free.
    - `prices` (string[]): An array of extracted price strings if the event has multiple price options.

---

### **Hook: `useEventCart`**

#### **State Variables**
1. **`selectedEvents`**:
   - **Type**: `{ event: EventType; priceIndex: number | null }[]`
   - Stores the currently selected events along with their selected price index (if applicable).

2. **`isModalOpen`**:
   - **Type**: `boolean`
   - Controls the visibility of the payment modal.

---

#### **Functions**

1. **`toggleEventSelection(event: EventType, priceIndex: number | null = null): void`**
   - Toggles the selection of an event and its price.
   - If the event is already selected, it deselects it. Otherwise, it selects the event, replacing any previous price selections.

2. **`isEventSelected(event: EventType, priceIndex: number | null = null): boolean`**
   - Checks if a specific event and price are selected.

3. **`handlePay(): void`**
   - Opens the payment modal.

4. **`closeModal(): void`**
   - Closes the payment modal.

---

#### **Computed Properties**

1. **`totalCost`**
   - **Type**: `number`
   - Computes the total cost of selected events. Parses the price from the event cost string and sums up the selected prices.

2. **`selectedEventTitles`**
   - **Type**: `string[]`
   - An array of titles for all selected events.

3. **`selectedEventPrices`**
   - **Type**: `string[]`
   - An array of price strings for selected events. Displays `"Free"` for free events.

---

#### **Return Value**
The hook returns the following properties and functions:
- `selectedEvents`: Array of currently selected events with their price indices.
- `totalCost`: The total cost of selected events.
- `toggleEventSelection`: Function to toggle event selection.
- `isEventSelected`: Function to check if an event is selected.
- `selectedEventTitles`: Array of titles of selected events.
- `selectedEventPrices`: Array of price strings for selected events.
- `isModalOpen`: Boolean indicating if the payment modal is open.
- `handlePay`: Function to handle payment button click.
- `closeModal`: Function to close the payment modal.

---

### **Example Usage**

```tsx
import useEventCart from "./useEventCart";
import { Event } from "../data/eventData";

const EventPage = ({ events }: { events: Event[] }) => {
  const {
    selectedEvents,
    totalCost,
    toggleEventSelection,
    isEventSelected,
    selectedEventTitles,
    selectedEventPrices,
    isModalOpen,
    handlePay,
    closeModal
  } = useEventCart();

  return (
    <div>
      <h1>Event Cart</h1>
      {events.map((event, index) => (
        <div key={index}>
          <h2>{event.title}</h2>
          <button onClick={() => toggleEventSelection(event, 0)}>
            {isEventSelected(event, 0) ? "Deselect" : "Select"}
          </button>
        </div>
      ))}
      <h3>Total Cost: ${totalCost.toFixed(2)}</h3>
      <button onClick={handlePay}>Pay</button>

      {isModalOpen && (
        <div>
          <h4>Payment Modal</h4>
          <button onClick={closeModal}>Close</button>
        </div>
      )}
    </div>
  );
};
```

This documentation provides an overview of the hook's purpose, state variables, functions, and usage, ensuring clarity and ease of understanding for developers.
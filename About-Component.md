## **About Component**

The `About` component is a React functional component that provides an overview of the Comox Valley Writers Society (CVWS), its history, and contact information. It features multiple sections for displaying the organization's background, history, newsletter subscription, and contact details, along with dynamic notifications and forms.

---

### **Dependencies**
1. **React**: Core library for building user interfaces.
2. **Ant Design**:
   - `Button`, `Col`, `Row`, `Form`, `Input`, `notification`: Ant Design components used for styling and interaction.
   - `Search`, `TextArea`: Specialized input fields from Ant Design for user interaction.
3. **Ant Design Icons**: Icons like `HeatMapOutlined`, `MailOutlined`, `PhoneOutlined`, and `UserOutlined` are used to enhance the UI.
4. **Material-UI Icons**: `Email` is imported from MUI for use in certain components.
5. **Custom Functions**:
   - `openNotificationWithIcon`: A utility function for showing notifications.
   - `addToGoogleSheet`: A function (assumed to be defined elsewhere) for adding data to a Google Sheet.

---

### **Props**
This component does not accept any props directly. It uses internal state for managing form inputs and notifications.

---

### **State**
- **`subEmail`**:
  - **Type**: `string`
  - Holds the email address entered by the user in the newsletter subscription form.

---

### **Section Overview**

The component contains multiple sections with distinct functionality:

#### **1. About CVWS**
- Displays information about the organization, its mission, and its activities.
- Features a background image and a call-to-action (CTA) button for contacting the organization.
- Content includes the mission of the CVWS and a note on the impact of COVID-19 on their meetings.

#### **2. Our History**
- Provides a historical overview of the CVWS, including the beginnings of the organization, notable milestones, and its relationship with other organizations like the Comox Valley Arts Council.
- Contains an image of a typewriter, emphasizing the literary focus of the organization.
- Text content includes key events and milestones in the organization's history.

#### **3. Stay Updated (Newsletter Subscription)**
- A section allowing users to subscribe to the CVWS newsletter.
- The form accepts an email address, and upon successful submission, displays a success notification.
- The subscription form uses the `onSubscribe` function to handle form submissions, and it triggers a success notification.

#### **4. Contact Us**
- Displays contact information for the CVWS, including:
  - **Location**: A map and address of the CVWS in Courtenay, BC.
  - **Email**: Email address for reaching out to the organization.
  - **Phone**: A contact number, though the label mistakenly says "Zip Code."
- Includes a Google Map iframe for displaying the organization's location.

- **Form Section**:
  - A contact form with fields for `Username`, `Email`, and `Message`.
  - The form uses Ant Design’s `Form` and `Input` components.
  - Upon form submission, the `onFinish` function sends a success notification and logs the form values.

---

### **Functions**

#### **`onFinish(values: any): void`**
- **Purpose**: Handles the form submission for the contact form.
- **Behavior**:
  - Displays a success notification upon successful submission.
  - Logs the form values in the console.

#### **`onSubscribe(event: React.FormEvent<HTMLFormElement>): void`**
- **Purpose**: Handles the subscription form submission for the newsletter.
- **Behavior**:
  - Prevents the default form submission.
  - Displays a success notification upon successful subscription.
  - Clears the email input field (`subEmail`).

---

### **Styling**
- The component utilizes **Tailwind CSS** for layout and styling:
  - Flexbox utilities for responsive layouts (`flex`, `flex-col`, `lg:flex-row`).
  - Custom colors like `bg-headingColor` and `bg-secondary` for section backgrounds.
  - Tailwind's `rounded-xl` and `shadow-lg` for image and container styling.
- **AOS Animations**: The component uses `data-aos` attributes for animations on scroll (requires AOS library).
  
---

### **Example Usage**
To integrate the `About` component into your application:
```tsx
import React from "react";
import About from "./About";

const App: React.FC = () => {
  return (
    <div>
      <About />
    </div>
  );
};

export default App;
```

---

### **Export**
The `About` component is exported as the default export for use in other parts of the application.

---

### **Summary of Key Features**
- **Responsive Layout**: Uses Flexbox to create responsive columns for different screen sizes.
- **Subscription Form**: Allows users to subscribe to a newsletter with email input.
- **Contact Form**: Provides a way for users to contact the organization.
- **History and About Content**: Detailed information on the CVWS’s background and historical significance.
- **Interactive Map**: Embedded Google Map to display the organization's location.
- **Dynamic Notifications**: Success notifications upon form submission using Ant Design’s notification API.

This documentation ensures clarity on the structure, functionality, and integration details of the `About` component.
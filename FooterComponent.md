The `FooterComponent` is a React functional component that renders a footer for the website. It includes two primary sections: "About Us" and "Get in Touch". The footer uses the `Layout` component from Ant Design, styled with Tailwind CSS, and includes social media links with icons. The layout is responsive, with different configurations for mobile and desktop devices.

---

### **Dependencies**
1. **React**: Core library for building user interfaces.
2. **Ant Design**:
   - `Layout`, `Row`, `Col`: Used for the layout structure and responsiveness.
   - `CaretRightOutlined`, `FacebookOutlined`, `InstagramOutlined`, `TwitterOutlined`: Ant Design icons for navigation and social media links.
3. **Tailwind CSS**: Utility-first CSS framework for styling.

---

### **Props**
The `FooterComponent` receives the following props:
1. **`collapsed`**:
   - **Type**: `boolean`
   - **Description**: A boolean that controls the width of the footer. If `collapsed` is `true`, the left margin of the footer is reduced to `0px`, otherwise, it is set to `200px`.

---

### **State**
This component does not maintain any internal state. It only relies on the `collapsed` prop passed from the parent to adjust the footer's layout.

---

### **Layout and Structure**
1. **`Footer`**:
   - The footer section uses Ant Design's `Footer` component, which is styled with a background image and dynamic margin based on the `collapsed` prop.
   - The footer is configured to always be at the bottom of the page and has a padding of `py-20` (vertical padding).
   
2. **Background Image**:
   - The footer background uses an image (`bgrd.jpg`), which is applied through the `style` property in the `Footer` component.

3. **Content Layout**:
   - The footer contains two columns:
     - **About Us**: Describes the Comox Valley Writers Society and its activities.
     - **Get in Touch**: Contains social media links (Facebook, Instagram, Twitter), each accompanied by an icon from Ant Design.

4. **Responsiveness**:
   - The layout uses Ant Design's `Row` and `Col` components to create a responsive grid.
     - On small screens (mobile), the content is stacked vertically.
     - On larger screens (tablet and desktop), the content is displayed side by side.
   - The `gutter={[32, 32]}` prop is used to add spacing between columns.

5. **Icons**:
   - **Social Media**: Social media icons are rendered with Ant Design's icon components (`FacebookOutlined`, `InstagramOutlined`, `TwitterOutlined`).
   - The icons are styled to match the rest of the footer's design, with appropriate spacing.

---

### **Styling**
- **Tailwind CSS**:
  - The `ml-[200px]` and `ml-[0px]` classes dynamically adjust the left margin of the footer depending on whether `collapsed` is `true` or `false`.
  - `text-headingColor`, `text-gray-500`, `font-arizonia`, `text-[24px]`, `text-[18px]`: These classes define text color, font size, and font family for various elements.
  - `cursor-pointer` is used for interactive list items, making them look clickable.
  - `leading-[2]` increases the line height for better readability.

- **Ant Design Classes**:
  - The `Footer`, `Row`, and `Col` components are from Ant Design, with the footer’s background image and grid layout controlled using Tailwind CSS.

---

### **Usage Example**

Here is an example of how to use the `FooterComponent` in a parent component:

```tsx
import React, { useState } from "react";
import FooterComponent from "./components/FooterComponent";

const App: React.FC = () => {
  const [collapsed, setCollapsed] = useState(false);

  return (
    <div>
      {/* Other content of the page */}
      <FooterComponent collapsed={collapsed} />
    </div>
  );
};

export default App;
```

---

### **Export**
The `FooterComponent` is exported as the default export, making it available for use in other parts of the application.

---

### **Summary of Key Features**
- **Responsive Layout**: The footer adapts to different screen sizes, switching between stacked and side-by-side layouts.
- **Social Media Links**: Includes social media links (Facebook, Instagram, Twitter) with Ant Design icons.
- **Dynamic Margin**: The `collapsed` prop dynamically adjusts the left margin of the footer based on the parent component's state.
- **Custom Styling**: The footer is styled using a combination of Ant Design and Tailwind CSS for flexibility and customization.

This documentation ensures that the `FooterComponent` is clear, reusable, and easy to integrate within any React application.
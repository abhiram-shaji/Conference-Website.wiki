## **Home Component**

The `Home` component is a React functional component designed to render the homepage of a website. It includes sections for a heading, conference details, programs, and additional customizable sections.

---

### **Dependencies**
- `React`: Core library for building user interfaces.
- `homeData`: Data object containing details like headlines, subheadings, background images, and call-to-action links for each section of the homepage.
- `Conference`: A component rendering details about a conference.
- `Programs`: A component rendering program details.

---

### **Components**

#### **1. Heading**
The `Heading` component is a visually prominent hero section, typically used as the first element on the page.

- **Props** (`HeadingProps` interface):
  - `tagline` (string): The main headline text.
  - `subHeading` (string): The subheading text providing more detail.
  - `src` (string): The URL of the background image.
  - `callToAction` (object):
    - `text` (string): Text for the call-to-action button.
    - `link` (string): URL the button navigates to.

- **Structure**:
  - Fullscreen hero section with a background image.
  - Headline and subheading text overlaid on a semi-transparent black background.
  - Call-to-action button linking to a specified URL.
  - Scroll-down indicator at the bottom center of the section.

---

#### **2. Section**
The `Section` component renders a flexible content block with an optional reversed layout.

- **Props** (`SectionProps` interface):
  - `tagline` (string): The section's headline text.
  - `subHeading` (string): The section's descriptive text.
  - `src` (string): The URL of the section image.
  - `reverse` (boolean, optional): Determines whether the image and text layout is reversed.
  - `callToAction` (object):
    - `text` (string): Text for the call-to-action button.
    - `link` (string): URL the button navigates to.

- **Structure**:
  - A two-column layout with text on one side and an image on the other.
  - Flexible layout: The `reverse` prop flips the order of text and image.
  - Call-to-action button linking to a specified URL.

---

#### **3. Home**
The `Home` component orchestrates the layout of the homepage.

- **Structure**:
  - Renders the `Heading` component with the first item in `homeData`.
  - Includes the `Conference` and `Programs` components.
  - Dynamically generates sections based on the `homeData` array.

- **Data Usage**:
  - Extracts data from `homeData` to populate the `Heading` and `Section` components, ensuring reusability and consistency.

---

### **homeData**
- **Structure**: An array of objects where each object represents data for a specific section of the homepage.
- **Example Data**:
  ```ts
  {
    headline: "Welcome to the Conference",
    subheadline: "Join us for a weekend of inspiration and learning.",
    backgroundImage: "/images/conference-bg.jpg",
    callToAction: {
      text: "Register Now",
      link: "/register"
    }
  }
  ```

---

### **Styling**
- **CSS Classes**: Includes Tailwind CSS classes for responsiveness, typography, alignment, and interactivity.
- **Key Styling Features**:
  - Fullscreen and responsive hero section for the `Heading`.
  - Two-column, flexible layout for the `Section` component.
  - Buttons with hover effects for call-to-actions.

---

### **Dynamic Features**
- **Responsive Design**:
  - Uses responsive classes from Tailwind CSS (`md:flex-row`, `lg:pl-24`, etc.) to ensure proper layout across devices.
- **Animation**:
  - The `Section` component uses a `data-aos` attribute for animations during scroll (requires AOS library integration).
- **Reusable Components**:
  - `Heading` and `Section` are reusable for any page that follows a similar layout structure.

---

### **Example Usage**
If you want to add a new section to the homepage:
1. Update the `homeData` array in `homeData.ts`.
2. Add the corresponding `Section` component in the `Home` component.

```tsx
<Section
  tagline="Explore New Opportunities"
  subHeading="Discover programs tailored to your interests."
  src="/images/programs.jpg"
  callToAction={{ text: "Learn More", link: "/programs" }}
/>
```

---

### **Export**
The `Home` component is exported as the default export, allowing it to be imported and used in the main application routing file.

--- 

This documentation ensures clarity about the components, their structure, purpose, and dynamic features, making the codebase easier to understand and maintain.
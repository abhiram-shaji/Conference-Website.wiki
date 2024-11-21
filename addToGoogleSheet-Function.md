## **addToGoogleSheet Function**

The `addToGoogleSheet` function is an asynchronous utility that sends form data to a Google Sheet via the SheetDB API. It makes a POST request to the SheetDB API endpoint using a provided API key and submits the data in JSON format.

---

### **Dependencies**
1. **React**:
   - This function is designed to be used within a React application, utilizing environment variables to access the API key.
   
2. **JavaScript Fetch API**:
   - Used to make an HTTP request to the SheetDB API to add the form data to a Google Sheet.

---

### **Parameters**
- **`formData`**:
   - **Type**: `{ formData: any }`
   - **Description**: The data to be sent to the Google Sheet. This is passed as a JSON object where `formData` represents the data to be saved in the sheet.

---

### **Function Logic**
1. **API URL Construction**:
   - The function dynamically constructs the API URL using `process.env.REACT_APP_API_KEY`. This API key is stored as an environment variable for security.
   
2. **POST Request**:
   - A POST request is made to the SheetDB API using the constructed URL.
   - The `Content-Type` is set to `application/json` to indicate that the request body is in JSON format.
   - The `formData` is stringified using `JSON.stringify()` and included in the body of the request.
   
3. **Response Handling**:
   - Once the request is sent, the function waits for the response and parses it as JSON using `response.json()`.
   - The result of the API call is logged to the console.

4. **Error Handling**:
   - If an error occurs during the fetch request, it is caught in the `catch` block, and the error is logged to the console.

---

### **Return Value**
- The function returns the `response` object from the `fetch()` call. The response contains details about the API call, such as the status and any data returned from the API.

---

### **Usage Example**

Here is an example of how to use the `addToGoogleSheet` function:

```tsx
import { addToGoogleSheet } from './path-to-your-function';

const formData = {
  Username: "JohnDoe",
  EventName: "Writing Workshop",
  Price: 100.00,
  Date: new Date().toLocaleString(),
};

addToGoogleSheet({ formData })
  .then(response => {
    console.log('Data successfully added to Google Sheet');
  })
  .catch(err => {
    console.error('Error adding data to Google Sheet', err);
  });
```

---

### **Environment Variables**
- **`REACT_APP_API_KEY`**: This environment variable should contain your SheetDB API key, which is required to authenticate the request with the SheetDB API. It can be set in your `.env` file like this:

```
REACT_APP_API_KEY=your-api-key-here
```

---

### **Error Handling**
- The function uses a `try-catch` block to handle errors that might occur during the HTTP request. Any errors encountered are logged to the console for debugging purposes.

---

### **Summary of Key Features**
- **POST Request**: Sends data to the Google Sheet using the SheetDB API.
- **Environment Variable**: Uses `REACT_APP_API_KEY` for API authentication.
- **Error Handling**: Logs any errors encountered during the fetch request.
- **Response Logging**: Logs the API response to the console for debugging.

This documentation explains the functionality and usage of the `addToGoogleSheet` function, ensuring it is clear and ready for integration within any React application that interacts with Google Sheets via the SheetDB API.
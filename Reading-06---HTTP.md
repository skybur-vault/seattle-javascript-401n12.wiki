**HTTP - HyperText Transfer Protocol:**
<br> Stateless application-layer protocol for communication between distributed systems. Allows for communication between a variety of hosts and clients, and supports a mixture of network configurations. It does not keep state between different message exchanges.

**Request/Response Pair:**
<br> Client sends an **HTTP Request Message**, the host returns an **HTTP Response Message**.

**Uniform Resources Locators (URLs):**
<br> An HTTP request message that is usually sent over Port 80, though a particular Port can be specified.

### HTTP Request Verbs
**GET:**
<br> *Fetches* an existing resource. The URL contains all of the information the server needs to locate and return the requested resource.
<br> **POST:**
<br> *Creates* a new resource. These request messages usually include a payload (body) that specifies the data for the new resource.
<br> **PUT:**
<br> *Updates* an existing resource. The payload (body) may contain the updated data for the resource.
<br> **DELETE:**
<br> *Deletes* an existing resource.

### Status Codes
Returned by the server, lets client know how to interpret the HTTP Response Message.
<br> **1XX:** Informational Messages
<br> **2XX:** Success
<br> **3XX:** Redirection
<br> **4XX:** Client Error
<br> **5XX:** Server Error
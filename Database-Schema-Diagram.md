<img width="706" alt="Screenshot 2024-03-11 at 1 00 59 PM" src="https://github.com/The-Final-East-Code/PredictoCrypto/assets/146587839/feb25a27-9a13-40ad-979e-e5456ab5ccdf">

Creating a detailed database schema diagram involves understanding the specific requirements of your application and its data models. Since I don't have the specific details of your project, I'll provide a generic example using the concept of a cryptocurrency tracking application. In this example, I'll consider three main data models: Users, Cryptocurrencies, and Alerts.

### Database Schema Diagram:

```plaintext
+-----------------+        +-----------------------+        +-------------+
|      Users      |        |   Cryptocurrencies   |        |   Alerts    |
+-----------------+        +-----------------------+        +-------------+
| - userId        |        | - cryptoId            |        | - alertId    |
| - username      |        | - name                |        | - userId     |
| - email         |        | - symbol              |        | - cryptoId   |
| - passwordHash  |        | - currentPrice        |        | - threshold  |
|                 |        | - marketCap           |        +-------------+
|                 |        | - volume24h           |
+-----------------+        |                       |
                           +-----------------------+
```

### Explanation of Data Models:

1. **Users:**
   - Properties:
     - userId (Primary Key)
     - username
     - email
     - passwordHash
   - Relationships:
     - Associated with the Alerts collection through userId.

2. **Cryptocurrencies:**
   - Properties:
     - cryptoId (Primary Key)
     - name
     - symbol
     - currentPrice
     - marketCap
     - volume24h
   - Relationships:
     - Associated with the Alerts collection through cryptoId.

3. **Alerts:**
   - Properties:
     - alertId (Primary Key)
     - userId (Foreign Key referencing Users collection)
     - cryptoId (Foreign Key referencing Cryptocurrencies collection)
     - threshold
   - Relationships:
     - Belongs to a single user (userId).
     - Belongs to a single cryptocurrency (cryptoId).

### Readme Explanation:

- **Users:**
  - Responsible for storing user information, including authentication details.
  - Allows users to customize their experience and set up personalized alerts.

- **Cryptocurrencies:**
  - Stores information about various cryptocurrencies, including their current prices and market data.
  - Enables users to view real-time data and historical performance.

- **Alerts:**
  - Allows users to set price alerts for specific cryptocurrencies.
  - Connects Users and Cryptocurrencies, indicating which user is interested in alerts for which cryptocurrency.


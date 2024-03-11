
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


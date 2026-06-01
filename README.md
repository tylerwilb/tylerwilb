- 👋 Hi, I’m @tylerwilb
- 👀 I’m interested in smart home automation. Making everything "talk"
- 🌱 I’m currently learning how to code
- 💞️ I’m looking to collaborate on life
- 📫 How to reach me i guess email at tylerwilb@icloud.com

## Brand-forward landing page

Open `index.html` in your browser to see the new Tylers Tech Company landing page. The page uses the refreshed cable-inspired logos (`assets/logo-mark.svg` and `assets/logo-lockup.svg`) and a blue-and-gold palette that matches the artwork.

## Azure database setup for user logins and documentation
Use **Azure SQL Database** to handle authenticated users and their documentation metadata. This keeps structured user records (emails, password hashes, roles) and references to stored documents in one managed, scalable service.

### 1) Create the database
1. In the Azure portal, create an **Azure SQL Database** (Standard/Basic SKU is fine for testing).
2. Choose or create a **SQL Server** and enable **Azure AD authentication** so you can avoid SQL logins where possible.
3. Note the fully qualified server name and create a database-level user for your app (least privilege).

### 2) Network and security
1. Enable **Azure AD-only authentication** (recommended) or create a strong SQL user.
2. Add a firewall rule allowing your app host (App Service/Container IP) to reach the database; keep public access locked down.
3. Turn on **Transparent Data Encryption (TDE)** (on by default) and **geo-redundant backup** if you need disaster recovery.

### 3) Schema starter
Run the following SQL to provision core tables for logins and document tracking:

```sql
CREATE TABLE app_users (
  user_id UNIQUEIDENTIFIER NOT NULL DEFAULT NEWSEQUENTIALID() PRIMARY KEY,
  email NVARCHAR(256) NOT NULL UNIQUE,
  password_hash VARBINARY(512) NOT NULL,
  role NVARCHAR(64) NOT NULL DEFAULT 'user',
  created_at DATETIME2 NOT NULL DEFAULT SYSUTCDATETIME(),
  last_login_at DATETIME2 NULL
);

CREATE TABLE user_documents (
  document_id UNIQUEIDENTIFIER NOT NULL DEFAULT NEWSEQUENTIALID() PRIMARY KEY,
  user_id UNIQUEIDENTIFIER NOT NULL,
  title NVARCHAR(512) NOT NULL,
  storage_url NVARCHAR(2048) NOT NULL,
  uploaded_at DATETIME2 NOT NULL DEFAULT SYSUTCDATETIME(),
  FOREIGN KEY (user_id) REFERENCES app_users(user_id)
);
```

Store document files themselves in **Azure Blob Storage**, and keep only the metadata and storage URL in `user_documents`.

### 4) Connection from the app
1. Set the connection string in your hosting environment (e.g., App Service → Configuration → `AZURE_SQL_CONNECTION_STRING`).
2. Use **Managed Identity** for the app if possible; grant it `db_datareader`/`db_datawriter` roles.
3. Use parameterized queries or an ORM to avoid SQL injection. Never store plaintext passwords—only strong salted hashes.

### 5) Optional: audit and monitoring
1. Enable **SQL Auditing** to Log Analytics/Storage for sign-in and data-access records.
2. Set up **SQL Alerts** for failed logins, DTU/CPU spikes, or storage limits.

<!---
tylerwilb/tylerwilb is a ✨ special ✨ repository because its `README.md` (this file) appears on your GitHub profile.
You can click the Preview link to take a look at your changes.
--->

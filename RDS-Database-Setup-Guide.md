# RDS Database Setup for Happy Beans

## Engine Version

We are using the **latest minor version of PostgreSQL 17 (17.4-R1)**.
- Latest minor releases provide **important security patches and
performance improvements**.

------------------------------------------------------------------------

## Template Selection

AWS offers pre-configured **templates** for different use cases.

-   **Production Template (Chosen)**
    Designed for high availability, performance, and durability.
    -   Pre-selects features such as **Multi-AZ** and **Provisioned IOPS
        storage**.
    -   Recommended for **live applications** where downtime and poor
        performance could result in revenue loss.
    -   Our site requires **speed and constant availability**, so this
        is the correct choice.
-   **Why Not Dev/Test**
    -   Uses smaller instances and disables high availability features
        to reduce cost.
    -   Intended only for **development and testing**, not production
        environments.

------------------------------------------------------------------------

## Availability & Durability

Ensures the database remains **online and protected from hardware
failures**.

-   Starting with **Single-AZ deployment** (1 instance) for simplicity.
-   We can extend later with replicas as we scale.

------------------------------------------------------------------------

## Settings

-   **DB instance identifier:** `rds-happy-beans`
-   **Master username:** `beansadmin`

------------------------------------------------------------------------

## Instance Configuration

Defines the CPU, memory, and network capacity of the database instance.

-   **Instance class:** `db.t4g.large` (2 vCPU, 8GB RAM)
    -   Ideal for **small production workloads** and **development
        environments**.
    -   Burstable instances are cost-effective for workloads with
        occasional spikes.

------------------------------------------------------------------------

## Storage

Storage determines speed and performance of the database.

-   **Type:** `gp3` (General Purpose SSD)
    -   Cost-effective and allows **independent tuning of IOPS &
        throughput**.
-   **IOPS (Input/Output Operations Per Second):**
    -   Higher IOPS = faster read/write performance.

------------------------------------------------------------------------

## Connectivity

Manages how applications securely connect to the database.

-   **VPC:** Private, isolated network where both DB and application
    live.
-   **EC2 Connection:** Application server already runs on EC2.
-   **Subnet group:** `project-rds-subnet-group`
-   **Security group:** `project-db`
-   **Database port:** `5432`

------------------------------------------------------------------------

## Database Authentication

Controls how users/applications authenticate.

-   Starting with **Password Authentication** (username + password).
-   **IAM Authentication** can be enabled later for stronger security.

------------------------------------------------------------------------

## Monitoring

-   **Database Insights - Standard** offers query-level monitoring, helping identify slow SQL queries and optimize performance.
-   Helps with **performance troubleshooting**.

------------------------------------------------------------------------

## Post-Deployment Steps

### 1. Connect to EC2 Instance

``` bash
ssh -i key-happy-beans.pem ubuntu@43.202.44.118
```

### 2. Install PostgreSQL Client

``` bash
sudo apt install -y postgresql-client
```

### 3. Connect to RDS Database

``` bash
psql --host=rds-happy-beans.cqsc6pyqhwww.ap-northeast-2.rds.amazonaws.com      --port=5432      --username=beansadmin      --dbname=postgres
```

Enter password for `beansadmin` when prompted.

------------------------------------------------------------------------

## Database Setup

### Create New Database

``` sql
CREATE DATABASE happy_beans;
```

### Connect to Database

``` sql
\c happy_beans;
```

### Create Users & Schema

``` sql
CREATE ROLE db_admin WITH LOGIN PASSWORD 'password';
CREATE ROLE app_user WITH LOGIN PASSWORD 'password';

-- Create schema owned by db_admin
CREATE SCHEMA happy_beans_schema AUTHORIZATION db_admin;

-- Grant app_user access
GRANT USAGE ON SCHEMA happy_beans_schema TO app_user;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA happy_beans_schema TO app_user;

-- Ensure future tables also inherit permissions
ALTER DEFAULT PRIVILEGES IN SCHEMA happy_beans_schema GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO app_user;

-- Sequences for auto-increment IDs
GRANT USAGE ON ALL SEQUENCES IN SCHEMA happy_beans_schema TO app_user;
ALTER DEFAULT PRIVILEGES IN SCHEMA happy_beans_schema GRANT USAGE ON SEQUENCES TO app_user;
```

------------------------------------------------------------------------

## Schema & Table Setup

### Set Default Schema for db_admin

``` sql
ALTER ROLE db_admin SET search_path TO happy_beans_schema;
```

### Create User Table

``` sql
-- ENUM type
CREATE TYPE happy_beans_schema.user_role AS ENUM ('USER', 'ADMIN', 'RESTAURANT_OWNER');

-- Table
CREATE TABLE happy_beans_schema.users (
    id BIGSERIAL PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    role happy_beans_schema.user_role NOT NULL DEFAULT 'USER',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Timestamp trigger
CREATE OR REPLACE FUNCTION happy_beans_schema.trigger_set_timestamp()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Attach trigger
CREATE TRIGGER set_timestamp
BEFORE UPDATE ON happy_beans_schema.users
FOR EACH ROW
EXECUTE PROCEDURE happy_beans_schema.trigger_set_timestamp();
```

------------------------------------------------------------------------

## Verification

### Check Table Structure

``` sql
\d happy_beans_schema.users;
```

Expected Output:

    Table "happy_beans_schema.users"
       Column   |            Type             | Nullable | Default
    ------------+-----------------------------+----------+---------------------------------------------------
     id         | bigint                      | not null | nextval('happy_beans_schema.users_id_seq'::regclass)
     email      | character varying(255)      | not null |
     password   | character varying(255)      | not null |
     first_name | character varying(100)      | not null |
     last_name  | character varying(100)      | not null |
     role       | happy_beans_schema.user_role| not null | 'USER'::happy_beans_schema.user_role
     created_at | timestamp with time zone    |          | now()
     updated_at | timestamp with time zone    |          | now()
    Indexes:
        "users_pkey" PRIMARY KEY, btree (id)
        "users_email_key" UNIQUE CONSTRAINT, btree (email)
    Triggers:
        set_timestamp BEFORE UPDATE ON happy_beans_schema.users FOR EACH ROW EXECUTE FUNCTION happy_beans_schema.trigger_set_timestamp()

### View Table Contents

``` sql
SELECT * FROM happy_beans_schema.users;
```

------------------------------------------------------------------------

## Spring Boot Integration

Update your `.env` file with database connection details using
**app_user** credentials:

    DB_URL=jdbc:postgresql://rds-happy-beans.cqsc6pyqhwww.ap-northeast-2.rds.amazonaws.com:5432/happy-beans
    DB_USERNAME=app_user
    DB_PASSWORD=your_app_user_password

Spring Boot will then use these settings to connect to the database.

------------------------------------------------------------------------

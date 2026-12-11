# DATABASE INTEGRITY, SECURITY AND RECOVERY

## 1. Laboratory Overview

### 1.1 Purpose

This laboratory develops practical skills for maintaining the correctness, confidentiality, availability, and recoverability of database information. Students will implement integrity constraints, manage database privileges, apply access-control policies, use transactions, and perform database backup and restoration.

The exercises use a Hospital Information System (HIS) as the practical context. The database contains representative information about patients, doctors, departments, medical records, laboratory requests and results, bills, and payments.

### 1.2 Learning Outcomes

After completing this laboratory, students should be able to:

1. Explain entity, referential, domain, and business-rule integrity.
2. Implement primary keys, foreign keys, `NOT NULL`, `UNIQUE`, `CHECK`, and `DEFAULT` constraints.
3. Test valid and invalid database operations and interpret constraint violations.
4. Explain authentication, authorization, confidentiality, accountability, and least privilege.
5. Create PostgreSQL login roles and group roles and manage privileges using `GRANT` and `REVOKE`.
6. Demonstrate DAC, MAC, RBAC, and ABAC using a practical HIS scenario.
7. Apply PostgreSQL Row-Level Security (RLS) to restrict access to selected records.
8. Explain the ACID properties and use `COMMIT` and `ROLLBACK`.
9. Create a logical database backup, restore it to a separate database, and verify the restored data.
10. Prepare a basic recovery plan using Recovery Point Objective (RPO) and Recovery Time Objective (RTO).

---

## 2. Preparation and Practice Database

### 2.1 Required Tools

- PostgreSQL database server
- pgAdmin 4 or `psql`
- Terminal or command prompt for `pg_dump` and `pg_restore`
- A text editor for preparing SQL scripts and the laboratory report

### 2.2 Create the Practice Database

Connect to a maintenance database such as `postgres` using an administrative account, then run:

```sql
CREATE DATABASE hmis_db;
```

Connect to `hmis_db` before creating the tables.

In pgAdmin, select the `hmis_db` database and open **Query Tool**. In `psql`, connect with:

```text
\c hmis_db
```

If the database already exists, connect to it instead of running `CREATE DATABASE` again. PostgreSQL does not support `CREATE DATABASE IF NOT EXISTS`.

---

## 3. Hospital Information System Practice Schema

If a complete, validated HIS schema is already available, students may use it instead. The following compact schema provides the tables and attributes required for all exercises in this manual.

Create the tables in the order shown so that referenced tables exist before foreign keys are defined.

### 3.1 Create Tables

```sql
CREATE TABLE departments (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE patients (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    phone VARCHAR(20) NOT NULL UNIQUE,
    email VARCHAR(150) UNIQUE,
    gender VARCHAR(20) NOT NULL
        CHECK (gender IN ('Male', 'Female')),
    date_of_birth DATE NOT NULL,
    address TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE doctors (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    department_id INTEGER NOT NULL
        REFERENCES departments(id),
    email VARCHAR(150) UNIQUE
);

CREATE TABLE medical_records (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    patient_id INTEGER NOT NULL
        REFERENCES patients(id),
    doctor_id INTEGER NOT NULL
        REFERENCES doctors(id),
    department_id INTEGER NOT NULL
        REFERENCES departments(id),
    visit_date TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    chief_complaint TEXT NOT NULL,
    diagnosis TEXT NOT NULL,
    treatment_plan TEXT,
    record_status VARCHAR(20) NOT NULL DEFAULT 'Active'
        CHECK (record_status IN ('Active', 'Completed', 'Archived')),
    security_level INTEGER NOT NULL DEFAULT 3
        CHECK (security_level BETWEEN 1 AND 4)
);

CREATE TABLE lab_requests (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    patient_id INTEGER NOT NULL
        REFERENCES patients(id),
    doctor_id INTEGER NOT NULL
        REFERENCES doctors(id),
    request_date TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    priority VARCHAR(20) NOT NULL DEFAULT 'Normal'
        CHECK (priority IN ('Normal', 'Urgent', 'Emergency')),
    status VARCHAR(30) NOT NULL DEFAULT 'Pending'
        CHECK (status IN ('Pending', 'In Progress', 'Completed', 'Cancelled')),
    clinical_notes TEXT
);

CREATE TABLE lab_results (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    request_id INTEGER NOT NULL
        REFERENCES lab_requests(id),
    technician_name VARCHAR(150) NOT NULL,
    result_details TEXT NOT NULL,
    performed_date TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE billing (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    patient_id INTEGER NOT NULL
        REFERENCES patients(id),
    total_amount NUMERIC(12,2) NOT NULL DEFAULT 0
        CHECK (total_amount >= 0),
    paid_amount NUMERIC(12,2) NOT NULL DEFAULT 0
        CHECK (paid_amount >= 0 AND paid_amount <= total_amount),
    status VARCHAR(30) NOT NULL DEFAULT 'Pending'
        CHECK (status IN ('Pending', 'Partially Paid', 'Paid', 'Cancelled')),
    billing_date DATE NOT NULL DEFAULT CURRENT_DATE
);

CREATE TABLE payments (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    billing_id INTEGER NOT NULL
        REFERENCES billing(id),
    amount NUMERIC(12,2) NOT NULL
        CHECK (amount > 0),
    payment_date TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    payment_method VARCHAR(50) NOT NULL
        CHECK (payment_method IN
            ('Cash', 'Card', 'Bank Transfer', 'Mobile Money', 'Insurance'))
);
```

### 3.2 Insert Synthetic Training Data

The following examples use fictional names and training data.

```sql
INSERT INTO departments (name)
VALUES
    ('Emergency'),
    ('Laboratory'),
    ('Finance'),
    ('Internal Medicine');

INSERT INTO patients
    (first_name, last_name, phone, email, gender, date_of_birth, address)
VALUES
    ('Aster', 'Bekele', '0911000001', 'aster@example.test',
     'Female', '1995-04-12', 'Training Address A'),
    ('Dawit', 'Kebede', '0911000002', 'dawit@example.test',
     'Male', '1988-09-20', 'Training Address B'),
    ('Marta', 'Example', '0911000003', 'marta@example.test',
     'Female', '2000-01-01', 'Training Address C');

INSERT INTO doctors (first_name, last_name, department_id, email)
VALUES
    ('Dr. Hana', 'Sample', 1, 'hana@example.test'),
    ('Dr. Bekele', 'Sample', 4, 'bekele@example.test');

INSERT INTO medical_records
    (patient_id, doctor_id, department_id, chief_complaint,
     diagnosis, treatment_plan, security_level)
VALUES
    (1, 1, 1, 'Fever', 'Example diagnosis A',
     'Example treatment A', 3),
    (2, 2, 4, 'Headache', 'Example diagnosis B',
     'Example treatment B', 4),
    (3, 1, 1, 'Cough', 'Example diagnosis C',
     'Example treatment C', 2);

INSERT INTO lab_requests
    (patient_id, doctor_id, priority, status, clinical_notes)
VALUES
    (1, 1, 'Urgent', 'Completed', 'Training request A'),
    (2, 2, 'Normal', 'Pending', 'Training request B');

INSERT INTO lab_results
    (request_id, technician_name, result_details)
VALUES
    (1, 'Technician Sample A', 'Training result A');

INSERT INTO billing (patient_id, total_amount, paid_amount, status)
VALUES
    (1, 500.00, 200.00, 'Partially Paid'),
    (2, 300.00, 0.00, 'Pending');

INSERT INTO payments (billing_id, amount, payment_method)
VALUES
    (1, 200.00, 'Cash');
```

Verify the inserted data:

```sql
SELECT * FROM departments;
SELECT * FROM patients;
SELECT * FROM doctors;
SELECT * FROM medical_records;
SELECT * FROM billing;
SELECT * FROM payments;
```

**Note:** The sample records use the generated IDs in insertion order. If you change the insertion sequence or reuse an existing database, inspect the actual IDs before running later examples.

---

## 4. Exercise 1 — Database Integrity Constraints

### 4.1 Introduction

Database integrity ensures that stored data is accurate, valid, and consistent. Constraints are rules enforced by the DBMS to prevent invalid data from being inserted or updated.

The main integrity categories demonstrated in this exercise are:

- **Entity integrity:** Each row must be uniquely identifiable.
- **Referential integrity:** A foreign-key value must refer to an existing parent record, subject to the defined foreign-key action.
- **Domain integrity:** A column value must belong to an allowed type, range, or set.
- **Business-rule integrity:** Data must satisfy rules defined by the organization's operations.

### 4.2 Entity Integrity — PRIMARY KEY

A primary key uniquely identifies each row and cannot contain `NULL`.

Inspect patient identifiers:

```sql
SELECT id, first_name, last_name
FROM patients
ORDER BY id;
```

Attempt to insert a duplicate primary-key value:

```sql
INSERT INTO patients
    (id, first_name, last_name, phone, gender, date_of_birth)
OVERRIDING SYSTEM VALUE
VALUES
    (1, 'Duplicate', 'Patient', '0911999999', 'Male', '1990-01-01');
```

**Expected result:** PostgreSQL rejects the insert because patient ID `1` already exists.

### 4.3 Referential Integrity — FOREIGN KEY

A foreign key ensures that a child row refers to an existing parent row.

Attempt to create a medical record for a patient who does not exist:

```sql
INSERT INTO medical_records
    (patient_id, doctor_id, department_id, chief_complaint, diagnosis)
VALUES
    (9999, 1, 1, 'Invalid reference test', 'Invalid patient reference');
```

**Expected result:** PostgreSQL rejects the insert because patient `9999` does not exist.

Query valid relationships:

```sql
SELECT
    mr.id AS record_id,
    p.first_name,
    p.last_name,
    d.full_name AS doctor,
    dep.name AS department,
    mr.diagnosis
FROM medical_records AS mr
JOIN patients AS p ON p.id = mr.patient_id
JOIN doctors AS d ON d.id = mr.doctor_id
JOIN departments AS dep ON dep.id = mr.department_id
ORDER BY mr.id;
```

### 4.4 Domain Integrity — CHECK

A `CHECK` constraint restricts values to an allowed range or set.

Attempt to insert an invalid gender:

```sql
INSERT INTO patients
    (first_name, last_name, phone, gender, date_of_birth)
VALUES
    ('Test', 'Person', '0911000010', 'Unknown', '1998-02-01');
```

**Expected result:** The insert is rejected because `Unknown` is not an allowed gender value.

Attempt to insert a negative bill amount:

```sql
INSERT INTO billing (patient_id, total_amount, paid_amount)
VALUES (1, -100.00, 0.00);
```

**Expected result:** The insert is rejected because `total_amount` cannot be negative.

### 4.5 NOT NULL, UNIQUE, and DEFAULT

**Test `NOT NULL`:**

```sql
INSERT INTO patients
    (last_name, phone, gender, date_of_birth)
VALUES
    ('MissingName', '0911000011', 'Male', '1990-01-01');
```

**Expected result:** The insert is rejected because `first_name` is required.

**Test `UNIQUE`:**

```sql
INSERT INTO patients
    (first_name, last_name, phone, gender, date_of_birth)
VALUES
    ('Another', 'Person', '0911000001', 'Female', '1992-05-05');
```

**Expected result:** The insert is rejected because the phone number already exists.

**Test `DEFAULT`:**

```sql
INSERT INTO billing (patient_id, total_amount)
VALUES (3, 150.00);

SELECT id, patient_id, paid_amount, status, billing_date
FROM billing
ORDER BY id DESC
LIMIT 1;
```

**Expected result:** `paid_amount` defaults to `0`, `status` defaults to `Pending`, and `billing_date` defaults to the current date.

### 4.6 Business-Rule Integrity

The billing table enforces the rule that the amount paid cannot exceed the total bill:

```sql
CHECK (paid_amount >= 0 AND paid_amount <= total_amount)
```

Test the rule:

```sql
UPDATE billing
SET paid_amount = total_amount + 100
WHERE id = 1;
```

**Expected result:** PostgreSQL rejects the update because the paid amount would exceed the total amount.

### 4.7 Referential Actions

By default, a foreign key uses `NO ACTION` unless another action is specified.

Attempt to delete a patient who has dependent medical or billing records:

```sql
DELETE FROM patients
WHERE id = 1;
```

**Expected result:** The deletion is rejected while dependent records exist.

Discuss the differences among:

- `RESTRICT`
- `CASCADE`
- `SET NULL`
- `NO ACTION`

Do not choose `ON DELETE CASCADE` automatically for medical or financial records. Deleting a patient should not unintentionally erase legally or operationally important history.

### 4.8 Student Tasks

1. Add a `UNIQUE` constraint to a suitable column in a practice table.
2. Add a `CHECK` constraint that restricts a payment amount to a positive value.
3. Create a foreign key between two related tables.
4. Test each constraint with one valid and one invalid operation.
5. Record the expected and actual results in a constraint test matrix.

---

## 5. Exercise 2 — Database Security and Access Control

### 5.1 Security Fundamentals

Database security protects information against unauthorized access, modification, disclosure, or destruction.

Key concepts:

- **Authentication:** Verifying the identity of a user.
- **Authorization:** Determining what an authenticated user is allowed to do.
- **Confidentiality:** Preventing unauthorized disclosure of information.
- **Least privilege:** Granting only the permissions required to perform a task.
- **Accountability:** Recording and reviewing important user actions.

Access control determines which users can perform which operations on which database objects or records.

### 5.2 Four Access-Control Techniques

This laboratory demonstrates four widely used access-control models:

1. **Discretionary Access Control (DAC):** Object owners or authorized administrators grant and revoke privileges.
2. **Role-Based Access Control (RBAC):** Permissions are assigned to roles, and users receive permissions through role membership.
3. **Mandatory Access Control (MAC):** A centrally defined policy uses security classifications and user clearance levels.
4. **Attribute-Based Access Control (ABAC):** Access decisions evaluate attributes of the user, resource, requested action, and environment.

The exercises use PostgreSQL roles, privileges, and Row-Level Security (RLS) to illustrate these models.

### 5.3 Exercise 2A — Discretionary Access Control (DAC)

#### Concept and HIS Scenario

In DAC, the owner of a database object, or an administrator with sufficient privileges, decides which users can access that object and which operations they can perform.

PostgreSQL commonly demonstrates DAC through:

- `GRANT` — gives privileges.
- `REVOKE` — removes privileges.
- Object ownership — determines who can manage an object and grant privileges, subject to PostgreSQL rules.

Assume the hospital has these users:

- `his_receptionist`: registers patients and views demographic information.
- `his_doctor`: reads patient and clinical information and manages medical records.
- `his_cashier`: views billing information and records payments.

#### Create Login Roles/User

Run as a PostgreSQL administrator:

```sql
CREATE USER his_receptionist WITH PASSWORD 'StrongPassword123';
CREATE USER his_doctor WITH PASSWORD 'StrongPassword123';
CREATE USER his_cashier WITH PASSWORD 'StrongPassword123';
```

This creates a user named his_receptionist, his_doctor, and his_cashier  with password authentications.

#### Grant Database and Schema Access

```sql
GRANT CONNECT ON DATABASE his_db
TO his_receptionist, his_doctor, his_cashier;

GRANT USAGE ON SCHEMA public
TO his_receptionist, his_doctor, his_cashier;
```

Allow the users to connect. Then grant permission to access the public schema to three PostgreSQL users (roles).

#### Grant Job-Specific Privileges

Receptionist:

```sql
GRANT SELECT, INSERT
ON TABLE patients
TO his_receptionist;
```

Doctor:

```sql
GRANT SELECT
ON TABLE patients, doctors
TO his_doctor;

GRANT SELECT, INSERT, UPDATE
ON TABLE medical_records
TO his_doctor;
```

Cashier:

```sql
GRANT SELECT
ON TABLE patients, billing
TO his_cashier;

GRANT SELECT, INSERT
ON TABLE payments
TO his_cashier;
```

#### Test DAC Permissions

Open separate database sessions using the corresponding login accounts.

As `his_receptionist`, run:

```sql
SELECT id, first_name, last_name, phone
FROM patients;

INSERT INTO patients
    (first_name, last_name, phone, gender, date_of_birth)
VALUES
    ('New', 'TrainingPatient', '0911000020', 'Female', '2001-01-10');

SELECT * FROM medical_records;
```

Expected results:

- The patient query is permitted.
- The patient insert is permitted, provided required sequence privileges are available.
- The medical-record query is denied because the receptionist has not been granted access to that table.

As `his_cashier`, run:

```sql
SELECT * FROM billing;

UPDATE billing
SET paid_amount = 100
WHERE id = 1;
```

Expected results:

- Reading billing information is permitted.
- Updating billing information is denied because the cashier has not been granted `UPDATE` on `billing`.

#### Revoke a Privilege

As administrator:

```sql
REVOKE INSERT ON TABLE patients
FROM his_receptionist;
```

Reconnect as `his_receptionist` and attempt another patient insert.

**Expected result:** The insert is denied.

#### DAC Observation

| User | Object | Operation | Expected result |
|---|---|---|---|
| Receptionist | `patients` | `SELECT` | Allowed |
| Receptionist | `patients` | `INSERT` | Allowed before `REVOKE` |
| Receptionist | `medical_records` | `SELECT` | Denied |
| Doctor | `medical_records` | `INSERT` | Allowed |
| Cashier | `billing` | `SELECT` | Allowed |
| Cashier | `billing` | `UPDATE` | Denied |

**Key point:** DAC is based on privileges assigned to database objects. It is flexible, but permissions and ownership must be managed carefully.

### 5.5 Exercise 2B — Role-Based Access Control (RBAC)

#### Concept and HIS Scenario

In RBAC, permissions are assigned to roles based on job responsibilities. Users receive permissions through membership in those roles.

A hospital may define roles such as:

- `role_receptionist`
- `role_doctor`
- `role_lab_technician`
- `role_cashier`
- `role_his_admin`

This approach is useful when many employees perform similar tasks.

#### Create Group Roles

Run as a database administrator:

```sql
CREATE ROLE role_receptionist NOLOGIN;
CREATE ROLE role_doctor NOLOGIN;
CREATE ROLE role_lab_technician NOLOGIN;
CREATE ROLE role_cashier NOLOGIN;
CREATE ROLE role_his_admin NOLOGIN;
```

`NOLOGIN` means these are group roles and cannot be used as direct login accounts.

#### Grant Permissions to Roles

Receptionist:

```sql
GRANT SELECT, INSERT ON patients TO role_receptionist;
```

Doctor:

```sql
GRANT SELECT ON patients, doctors TO role_doctor;
GRANT SELECT, INSERT, UPDATE ON medical_records TO role_doctor;
GRANT SELECT ON lab_results TO role_doctor;
GRANT SELECT, INSERT ON lab_requests TO role_doctor;
```

Laboratory technician:

```sql
GRANT SELECT ON lab_requests TO role_lab_technician;
GRANT SELECT, INSERT ON lab_results TO role_lab_technician;
```

Cashier:

```sql
GRANT SELECT ON patients, billing TO role_cashier;
GRANT SELECT, INSERT ON payments TO role_cashier;
```

Hospital administrator — broad privileges for teaching purposes only:

```sql
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public
TO role_his_admin;

GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA public
TO role_his_admin;
```

For production, avoid broad privileges where narrower grants are sufficient. A production database-administrator design requires additional ownership, maintenance, and security considerations.

#### Create Login Users

```sql
CREATE ROLE staff_amina LOGIN PASSWORD 'ReplaceWithStrongPassword5';
CREATE ROLE staff_dawit LOGIN PASSWORD 'ReplaceWithStrongPassword6';
CREATE ROLE staff_sara LOGIN PASSWORD 'ReplaceWithStrongPassword7';
CREATE ROLE staff_mekdes LOGIN PASSWORD 'ReplaceWithStrongPassword8';
```

Grant database connection and schema usage:

```sql
GRANT CONNECT ON DATABASE his_db
TO staff_amina, staff_dawit, staff_sara, staff_mekdes;

GRANT USAGE ON SCHEMA public
TO staff_amina, staff_dawit, staff_sara, staff_mekdes;
```

#### Assign Users to Roles

```sql
GRANT role_receptionist TO staff_amina;
GRANT role_doctor TO staff_dawit;
GRANT role_lab_technician TO staff_sara;
GRANT role_cashier TO staff_mekdes;
```

Grant sequence privileges to roles only where required by the table design. For example, a teaching database may use:

```sql
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public
TO role_receptionist, role_doctor, role_lab_technician, role_cashier;
```

#### Test RBAC

Connect as `staff_sara` (laboratory technician):

```sql
SELECT * FROM lab_requests;

INSERT INTO lab_results
    (request_id, technician_name, result_details)
VALUES
    (2, 'Technician Sample B', 'Training laboratory result');

SELECT * FROM billing;
```

Expected results:

- Reading laboratory requests is permitted.
- Inserting a result is permitted if the referenced request exists and required sequence privileges are available.
- Reading billing information is denied.

Connect as `staff_mekdes` (cashier):

```sql
SELECT * FROM billing;

INSERT INTO lab_results
    (request_id, technician_name, result_details)
VALUES
    (2, 'Unauthorized Example', 'This operation should be denied');
```

Expected results:

- Reading billing information is permitted.
- Inserting laboratory results is denied.

#### Change a User's Role

Suppose Amina moves from reception to cashier:

```sql
REVOKE role_receptionist FROM staff_amina;
GRANT role_cashier TO staff_amina;
```

Amina now receives the privileges of the cashier role rather than the receptionist role.

#### RBAC Observation

| User | Assigned role | Example permitted activity |
|---|---|---|
| `staff_amina` | Receptionist | Register patients |
| `staff_dawit` | Doctor | Manage clinical records |
| `staff_sara` | Laboratory technician | Enter laboratory results |
| `staff_mekdes` | Cashier | Record payments |

**Key point:** RBAC simplifies administration by managing permissions centrally through roles. When an employee changes job, the administrator can change role membership instead of modifying many individual grants.


## Activity 1: MAC;
1. Create a user named lab_hermela.
2. Allow the user to view laboratory requests.
3. Allow the user to insert laboratory results.
4. Test the permissions;


## Activity 2: RBAC;
1. Create a role named role_pharmacist.
2. Grant the role permission to view patients.
3. Create a login user named pharmacist_abebe.
4. Assign pharmacist_abebe to role_pharmacist.
5. Test whether the pharmacist can access billing information.
6. Assign another user to the pharmacist role.
7. Revoke the pharmacist role from pharmcist_abebe.
8. Explain why RBAC simplifies database permission management.

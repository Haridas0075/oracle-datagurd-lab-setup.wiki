# Configure the Primary and Standby Oracle Databases

This lab guide describes how to prepare an Oracle primary database and a physical standby, configure Oracle Net connectivity, and create the standby with RMAN active database duplication.

> **Before you begin:** This is a lab example, not a production-ready change plan. Replace sample host names, service names, Oracle paths, and database identifiers with values for your environment. Confirm the Oracle version, storage layout, and Data Guard requirements before running commands. Take and verify a current backup before making configuration changes.

## Database names used in this guide

| Role | Oracle SID | `DB_NAME` | `DB_UNIQUE_NAME` | TNS alias |
|---|---|---|---|---|
| Primary | `prod` | `prod` | `prod` | `prod` |
| Physical standby | `prods` | `prod` | `prods` | `prods` |

The physical standby uses the same `DB_NAME` as the primary. The standby SID, `DB_UNIQUE_NAME`, password-file name, and network alias use `prods` in this example.

## Prerequisites

- Oracle Database software is installed on both hosts, and the primary database is available.
- The primary and standby hosts can resolve and reach one another over the configured Oracle Net listener ports.
- Listener and TNS entries are configured on both hosts for `prod` and `prods`.
- A password file is available to the standby host and is protected with appropriate file permissions.
- The sample directories and standby redo log locations below exist or have been adapted to the standby host's storage layout.

## 1. Create the primary database

Create the primary database with `DB_NAME=prod`. The screenshots show the database creation settings used in this lab.

<img width="473" height="331" alt="Oracle Database Configuration Assistant create-database screen" src="https://github.com/user-attachments/assets/9f2d0142-7c36-41db-bbf1-244a5a4dfc7c" />
<img width="643" height="494" alt="Primary database creation settings, first screen" src="https://github.com/user-attachments/assets/2158394c-e292-4897-9493-5ad4e49ed7b9" />
<img width="461" height="433" alt="Primary database creation settings, second screen" src="https://github.com/user-attachments/assets/663f23cf-d633-4f0c-8c50-192fbae2d513" />
<img width="918" height="507" alt="Primary database creation settings, final screen" src="https://github.com/user-attachments/assets/d0ca7915-7e18-4c96-bc85-616c9bf894c2" />
<img width="448" height="197" alt="Primary database creation result" src="https://github.com/user-attachments/assets/926f224f-b6af-491c-9324-000bbfba4e0e" />

## 2. Configure the primary listener

Configure the primary listener and service so the database is reachable using the `prod` TNS alias. Adapt the listener and service values to match the host configuration.

<img width="534" height="259" alt="Primary listener and service configuration" src="https://github.com/user-attachments/assets/4530959d-34bf-415b-b889-eab0e3e48a46" />

## 3. Prepare the standby host

Copy the primary password file to the standby host using a secure method. Do not expose database passwords in shell history, screenshots, or shared logs.

<img width="782" height="101" alt="Copying the password file to the standby host" src="https://github.com/user-attachments/assets/bf73a11f-632a-42a3-9e73-c8a16f1b3c5f" />

Rename the standby copy to match the standby SID. In this example, the file is named `orapwprods`.

<img width="419" height="159" alt="Renaming the standby password file" src="https://github.com/user-attachments/assets/5f4cd5c6-c82d-4714-b40f-684b4cae74c7" />

Create the required Oracle directories on the standby host. Update the paths to match the host's storage layout.

<img width="572" height="139" alt="Creating Oracle directories on the standby host" src="https://github.com/user-attachments/assets/8d08e8ca-ead7-42f8-8573-c402589d8b9e" />

Add the standby SID `prods` to the host's Oracle environment configuration (for example, `/etc/oratab`) and set the environment to that SID when working on the standby. The standby database's `DB_NAME` remains `prod`.

<img width="486" height="383" alt="Adding the standby SID to the Oracle environment configuration" src="https://github.com/user-attachments/assets/fee30409-4472-4565-abec-f15ae14c1f48" />

Create the standby initialization parameter file as `initprods.ora` in the Oracle database parameter-file directory. Use values and paths appropriate for the standby host.

<img width="317" height="75" alt="Creating the standby initialization parameter file" src="https://github.com/user-attachments/assets/96ad851d-67a9-41ea-95b3-ebb37e4054a8" />

Set the Oracle environment to the standby SID and start the instance in `NOMOUNT` mode.

<img width="377" height="332" alt="Starting the standby instance in NOMOUNT mode" src="https://github.com/user-attachments/assets/06f6ed39-426c-4407-9608-ca672ff733dc" />

## 4. Configure standby Oracle Net connectivity

Configure a listener and TNS entry on the standby host. Confirm that the service names, host names, and listener ports match the entries configured on the primary.

<img width="458" height="395" alt="Standby listener configuration" src="https://github.com/user-attachments/assets/18e45643-2adb-4d9e-a894-af59e9651455" />
<img width="727" height="242" alt="Standby TNS configuration" src="https://github.com/user-attachments/assets/ccf25fa5-f90c-4ab5-8f24-df7ea4752fe4" />

Start the listener on both hosts. From each host, test name resolution and listener reachability for both aliases:

```text
tnsping prod
tnsping prods
```

`tnsping` confirms that the alias resolves and the listener can be reached; it does not by itself verify that a database connection can be established.

<img width="798" height="233" alt="Testing Oracle Net connectivity from the primary host" src="https://github.com/user-attachments/assets/18eea0e3-44ee-4aa4-b5d1-05bcfbc30e5c" />
<img width="799" height="179" alt="Testing Oracle Net connectivity from the standby host" src="https://github.com/user-attachments/assets/83b774da-984c-4c4f-bc0a-29f961a08156" />

## 5. Prepare the primary database

Confirm that the primary is in `ARCHIVELOG` mode and take a full, verified backup before proceeding.

<img width="521" height="278" alt="Checking archive logging and preparing a primary database backup" src="https://github.com/user-attachments/assets/4ac1a6ed-b96f-4f3f-bfc2-50b6c7cc32b2" />

In SQL*Plus as `SYSDBA`, run the following statements on the **primary only**. Review each parameter and destination against the actual database names, network aliases, and Data Guard configuration.

```sql
ALTER DATABASE FORCE LOGGING;
ALTER SYSTEM SWITCH LOGFILE;

SELECT a.GROUP#, a.THREAD#, a.BYTES/1024/1024, a.MEMBERS,
       a.SEQUENCE#, a.STATUS, b.TYPE, b.MEMBER
FROM   v$log a, v$logfile b
WHERE  a.GROUP# = b.GROUP#;

SHOW PARAMETER db_name;
SHOW PARAMETER db_unique_name;

ALTER SYSTEM SET LOG_ARCHIVE_DEST_2=
  'SERVICE=prods NOAFFIRM ASYNC VALID_FOR=(ONLINE_LOGFILES,PRIMARY_ROLE) DB_UNIQUE_NAME=prods';
ALTER SYSTEM SET LOG_ARCHIVE_DEST_STATE_2=ENABLE;
ALTER SYSTEM SET LOG_ARCHIVE_CONFIG='DG_CONFIG=(prod,prods)';
ALTER SYSTEM SET LOG_ARCHIVE_MAX_PROCESSES=30;
ALTER SYSTEM SET REMOTE_LOGIN_PASSWORDFILE=EXCLUSIVE SCOPE=SPFILE;

SELECT name, open_mode, database_role, protection_mode
FROM   v$database;
```

The `REMOTE_LOGIN_PASSWORDFILE` change is scoped to the server parameter file. Apply any required restart during an approved maintenance window.

FAL settings belong on the standby. The RMAN block below sets `FAL_SERVER=prod` for the standby; do not apply the original example's `FAL_SERVER=PRODS` and `FAL_CLIENT=PROD` values on the primary.

<img width="872" height="279" alt="Primary Data Guard parameter configuration" src="https://github.com/user-attachments/assets/a24d688b-beeb-4caa-aa14-3c53fe6af77c" />
<img width="701" height="358" alt="Reviewing the primary database configuration" src="https://github.com/user-attachments/assets/9c3f377f-3663-44ad-b537-8c0b8e8a0f24" />

## 6. Add standby redo logs on the primary

The following example adds standby redo log groups 4 through 7, each sized at 200 MB. Check existing log-group numbers, thread count, redo-log size, and storage paths first; adjust these values to fit the environment and avoid collisions. Configure at least one more standby redo log group per thread than the number of online redo log groups, and use a matching log size.

```sql
ALTER DATABASE ADD STANDBY LOGFILE THREAD 1 GROUP 4
  ('/u01/app/oracle/oradata/PROD/standby_redo04.log') SIZE 200M;
ALTER DATABASE ADD STANDBY LOGFILE THREAD 1 GROUP 5
  ('/u01/app/oracle/oradata/PROD/standby_redo05.log') SIZE 200M;
ALTER DATABASE ADD STANDBY LOGFILE THREAD 1 GROUP 6
  ('/u01/app/oracle/oradata/PROD/standby_redo06.log') SIZE 200M;
ALTER DATABASE ADD STANDBY LOGFILE THREAD 1 GROUP 7
  ('/u01/app/oracle/oradata/PROD/standby_redo07.log') SIZE 200M;
```

<img width="459" height="320" alt="Adding standby redo logs" src="https://github.com/user-attachments/assets/4715bbe7-2fbe-4e83-962d-7ac89f4d220e" />
<img width="522" height="368" alt="Verifying standby redo log configuration" src="https://github.com/user-attachments/assets/2a889b24-32d5-4108-89ea-c098f46be0dc" />

## 7. Duplicate the primary as a physical standby

From the standby host, connect RMAN to both databases. This prompt-based example avoids putting a password directly in the command line:

```text
rman target sys@prod auxiliary sys@prods
```

Enter the complete RMAN `DUPLICATE` block below. Replace all sample directory paths with valid standby paths. `NOFILENAMECHECK` is appropriate only when you have verified that the primary and standby files cannot overwrite one another (for example, they are on separate hosts with separate storage).

```text
RUN {
  DUPLICATE TARGET DATABASE FOR STANDBY FROM ACTIVE DATABASE
    SPFILE
      PARAMETER_VALUE_CONVERT 'prod','prods'
      SET DB_NAME='prod'
      SET DB_UNIQUE_NAME='prods'
      SET STANDBY_FILE_MANAGEMENT='AUTO'
      SET audit_file_dest='/u01/app/oracle/admin/prods/adump'
      SET db_recovery_file_dest='/u01/app/oracle/fast_recovery_area'
      SET fal_server='prod'
      SET control_files='/u01/app/oracle/oradata/PRODS/control01.ctl',
                        '/u01/app/oracle/fast_recovery_area/PRODS/control02.ctl'
    NOFILENAMECHECK;
}
```

The original lab screenshot for this step has been omitted because it displays a password in the command line. Use the prompt-based connection example above and confirm that the duplication completes successfully in RMAN.

## 8. Verify the standby

After duplication, connect to the standby and confirm its identity and role. Also review the database alert log and Data Guard transport/apply status for errors.

```sql
SELECT name, db_unique_name, open_mode, database_role
FROM   v$database;
```

Expected identity values for this example are `NAME=PROD`, `DB_UNIQUE_NAME=PRODS`, and `DATABASE_ROLE=PHYSICAL STANDBY`. Confirm that redo is being received and applied before considering the setup complete.

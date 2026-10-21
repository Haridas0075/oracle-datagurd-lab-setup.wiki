Once the database cloning process is done, check the database status using this command

Run all the commands one by one for the standby database

select name,open_mode,database_role,protection_mode from v$database;
SQL> recover managed  standby database disconnect from session;
SQL> recover managed  standby database cancel;
SQL> alter database open;
SQL> select name,open_mode,database_role,protection_mode from v$database;
SQL> recover managed  standby database disconnect from session;
SQL> select max(sequence#) from v$archived_log;
SQL> SELECT * FROM V$ARCHIVE_GAP;
SQL> select message from v$dataguard_status
 



<img width="521" height="247" alt="image" src="https://github.com/user-attachments/assets/bd00965e-feb3-44fa-951c-6aff10912554" />


 

<img width="544" height="389" alt="image" src="https://github.com/user-attachments/assets/62f7310d-2a56-4ddf-b879-819df43b4def" /> 

<img width="544" height="389" alt="image" src="https://github.com/user-attachments/assets/e238b49a-6d51-443d-b0c5-a55cdb60a4bd" />


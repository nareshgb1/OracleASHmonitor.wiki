Welcome to the OracleASHmonitor wiki!

Here are some useful scripts that work on the v$active_session_history (ASH for short) view. As you can see from the documentation, the ASH contains per second samples for each session that is active in the database and shows the session state/event (waiting on an event or ON CPU),  and sql_id of the SQL being executed among other things. Among other useful columns, is “module” which can give an indication of what process/application the session belongs to, e.g. which tuxedo server is a session belong to. 

With the module, sql, event information, we can come up with some useful reports that can quickly point to current bottlenecks (It’s probably not too different from the Enterprise Manager charts, but some of us are command line junkies J)

The rtop.sql shows what the database has been doing in the last 15 minutes in the form of a pivot table showing 
- on an average in each minute, how many sessions were doing sql execution, parse, hard parse, connection managemtn and how busy were the Background processes
- how many sessions waited on each wait class on an average in each minute
- how many sessions waited on each event on an average in each minute
- how many sessions were executing each sql (sql_id) on an average in each minute 
- how many sessions were executing for each module on an average in each minute 


Here is some sample output during an issue investigation

in this case, at about 11;45 AM (T_6 - so 6 minutes prior), there was a spike in DB activity

##processes were in sql execution mostly, parsing and connection managemtn was minimal (so no literal sql and connection storms)

Process States in previous 15 minutes -  at 02/16 11:51:14

                                       Average
INST Process State                       Count    T_1    T_2    T_3    T_4    T_5    T_6    T_7    T_8    T_9   T_10   T_11   T_12   T_13   T_14   T_15
---- -------------------------------- -------- ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------
   3 sql exec                            22.41    9.8    9.5   14.9   13.8   12.8  158.3   21.1   22.6   11.4    7.0   10.3    8.0   12.5   14.7    6.3
                                          1.41    1.3    1.1    1.3    1.5    1.7    1.2    1.3    1.5    1.7    1.3    1.2    1.2    2.0    1.6    1.1
     BG process                           1.21     .8     .5     .9    1.6    1.6    2.0    1.2    1.5    1.3     .8     .9    1.0    1.8    1.5     .6
     parse                                 .53     .4     .5     .4     .5     .5     .6     .6     .7     .5     .7     .5     .6     .7     .5     .3
     hard parse                            .04            .3     .0     .0            .1                   .1     .0     .0     .0            .0
     conn mgmt                             .01     .0            .0     .0     .0     .0                          .1     .0     .0

   4 sql exec                            31.15    8.2    6.7    9.9   10.0   10.6  257.4   39.7   52.2   10.5    7.1   12.6    8.6   11.4   11.7    6.1
                                          1.29     .9    1.2    1.4    1.4    1.8    1.5     .9    1.5    1.3    1.1    1.1    1.2    1.5    1.3    1.0
     BG process                            .99     .7    1.3    1.2     .8     .9    1.6    1.2     .9    1.0     .5    1.0    1.0    1.1     .8     .7
     parse                                 .43     .4     .4     .3     .4     .5     .3     .5     .3     .6     .5     .5     .5     .4     .4     .3
     hard parse                            .02     .0            .0     .1     .2            .0            .0            .0     .0     .0
     conn mgmt                             .01                                        .2     .0                   .0

## looking at breakup by wait class - it was mostly cluster and concurrency waits

                                       Average
INST Process State                       Count    T_1    T_2    T_3    T_4    T_5    T_6    T_7    T_8    T_9   T_10   T_11   T_12   T_13   T_14   T_15
---- -------------------------------- -------- ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------
   3 Cluster                             10.24    2.1    1.5    2.5    2.4    2.3  103.0   12.8   12.0    1.7    1.3    2.8    1.6    2.1    3.4    1.3
     User I/O                             7.09    5.4    6.2   10.7    9.6    8.8    7.2    5.3    7.7    7.8    4.5    5.8    4.3    8.5    9.2    3.5
     CPU                                  3.92    4.1    3.7    3.5    3.8    3.8    4.5    3.8    4.4    4.0    3.3    3.4    4.1    4.4    4.2    3.1
     Concurrency                          2.56     .0            .1     .1     .0   36.1    1.3     .6     .0            .0     .0     .0     .1
     Application                           .65                          .0           9.1     .2     .2                          .2
     System I/O                            .45     .3     .1     .3     .7     .7     .3     .5     .4     .6     .2     .4     .2    1.1     .8     .2
     Commit                                .36     .2     .3     .4     .5     .7     .3     .2     .5     .7     .2     .3     .2     .6     .3     .2
     Other                                 .32     .2     .1     .2     .3     .3    1.9     .2     .3     .3     .2     .3     .1     .2     .3     .2
     Network                               .04     .0     .1     .0     .1     .1     .1            .0            .0     .0     .1     .1     .0

   4 Cluster                             21.73    4.8    2.0    4.2    2.2    2.5  208.6   34.5   43.2    2.1    1.7    5.8    2.5    2.4    4.6    1.8
     User I/O                             4.74    2.0    3.3    4.5    6.2    6.4    4.5    2.8    5.8    6.5    3.8    4.9    4.3    6.7    5.3    3.1
     CPU                                  3.32    3.0    3.4    3.0    3.4    3.3    3.1    3.4    3.1    3.5    3.0    3.8    3.5    3.8    3.2    2.5
     Concurrency                          2.53     .1     .0     .1     .0     .1   35.5     .7    1.5                   .0     .0     .1     .0
     Application                           .59     .0     .0     .0            .0    8.1     .3     .2                   .0     .0     .0     .1     .0
     Commit                                .43     .1     .2     .6     .5    1.1     .5     .1     .6     .6     .4     .3     .3     .7     .4     .2
     System I/O                            .40     .2     .5     .4     .4     .4     .4     .6     .4     .5     .2     .3     .4     .7     .5     .3
     Other                                 .11     .1     .1     .1     .2     .2     .3     .0     .1     .1     .1     .1     .1     .1     .0     .1
     Network                               .03            .1     .1     .0     .0            .1     .0     .0            .0     .1            .0     .0

## The event waits section shows the gc waits - we can see 'gc congestion waits' (this was ultimately related to CPU 0 processing all interrupts due to IRQ balance not running and thus causing congestion waits for the GCS server processes [and possibly other servier wide issues too0) 

                                       Average
INST Process State                       Count    T_1    T_2    T_3    T_4    T_5    T_6    T_7    T_8    T_9   T_10   T_11   T_12   T_13   T_14   T_15
---- -------------------------------- -------- ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------
   3 cell single block physical read      6.75    4.5    5.7    9.8    9.3    8.5    7.0    5.1    7.5    7.6    4.4    5.6    4.3    8.2    8.9    3.4
     CPU                                  3.92    4.1    3.7    3.5    3.8    3.8    4.5    3.8    4.4    4.0    3.3    3.4    4.1    4.4    4.2    3.1
     gc buffer busy acquire               3.58     .0     .0     .1     .0     .1   51.3    1.5     .4     .1     .0     .0     .0     .1     .1     .0
     enq: TX - index contention           2.42     .0            .0     .0          34.3    1.3     .6                   .0     .0     .0     .0
     gc current grant busy                1.90     .5     .2     .4     .3     .2   16.5    4.4    3.8     .3     .2     .6     .2     .3     .6     .1
     gc buffer busy release               1.03     .0            .1     .0     .1   14.8     .2     .2     .0            .1                   .0
     gc cr grant congested                 .89     .0            .1     .0           7.3    3.0    2.8                   .1     .1     .1
     gc current block 2-way                .85     .7     .6     .7    1.2     .8    1.3     .8    1.2     .6     .6     .7     .5     .8    1.4     .6
     enq: TX - row lock contention         .64                          .0           9.0     .2     .2                          .2
     gc cr grant 2-way                     .62     .4     .3     .5     .4     .6    1.9     .6    1.1     .4     .2     .6     .5     .5     .9     .3

   4 gc current block congested           4.93     .6     .0     .4            .1   47.8    9.7   13.3                  1.2     .1            .1     .0
     cell single block physical read      4.27    1.9    3.2    4.4    5.9    6.1    4.2    2.7    5.1    5.5    2.9    4.1    3.4    5.8    5.1    3.0
     gc buffer busy release               3.82                   .1            .0   55.1    1.6     .6                                 .0            .0
     CPU                                  3.32    3.0    3.4    3.0    3.4    3.3    3.1    3.4    3.1    3.5    3.0    3.8    3.5    3.8    3.2    2.5
     gc current block 2-way               2.89    1.7     .8    1.2     .8    1.1   20.0    4.5    5.5     .8     .8    1.1     .9    1.0    1.9     .7
     gc current grant busy                2.10     .7     .2     .7     .3     .4   16.4    4.0    5.4     .2     .2     .7     .5     .4     .6     .4
     gc cr grant congested                1.99     .2     .0     .2            .1   16.8    4.4    6.8                   .8     .1            .0     .0
     gc buffer busy acquire               1.47     .1     .0     .1     .1          16.7    2.4    2.0     .0     .1     .2     .1     .1     .1
     enq: TX - index contention           1.32                   .0     .0     .1   18.2     .3    1.1                   .0     .0     .0
     gc cr grant 2-way                    1.24     .7     .4     .7     .6     .5    7.6    2.2    2.4     .5     .3     .7     .2     .4     .9     .4
     buffer busy waits                    1.21     .0     .0                        17.3     .4     .4                                 .1
     gc cr block congested                1.20     .1     .0     .1            .0   11.5    2.8    2.9                   .4     .0            .1
     gc cr block 2-way                     .69     .4     .3     .3     .2     .2    5.1     .9    1.2     .2     .2     .3     .2     .3     .5     .2
     enq: TX - row lock contention         .59     .0     .0     .0            .0    8.1     .3     .2                   .0     .0     .0     .1     .0
     gc current grant congested            .52     .1            .0                  4.9    1.1    1.4                   .2     .1

## breakup of activity by sql-Id

                    Average
INST SQL_ID           Count    T_1    T_2    T_3    T_4    T_5    T_6    T_7    T_8    T_9   T_10   T_11   T_12   T_13   T_14   T_15
---- ------------- -------- ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------
   3                   2.59    1.9    1.5    2.1    3.1    3.4    3.0    2.4    3.2    3.1    2.1    2.3    2.3    3.6    2.8    1.6
     0prbtzvy9sc37     1.84     .1     .1     .2     .1     .1   24.8     .6     .6     .1     .1     .2     .2     .2     .2     .1
     cqj09f524t3tf      .99     .6     .7     .9     .9     .9    2.3    1.2    1.2     .9     .6     .8     .6    1.0    1.5     .6
     gztmhrbq3tykf      .86    2.0    1.9    2.0    1.8    1.0    1.0    1.0    1.0     .9
     3z5qbkz7wvbf3      .52     .0     .0     .1     .1     .0    6.8     .5     .2     .0     .1     .0     .0     .1     .1
     5kur8u3rv75gf      .50     .2     .2     .3     .4     .3    1.9     .9    1.0     .4     .3     .3     .3     .4     .4     .2
     7qtm556qhd6pg      .47     .0            .0            .1    6.5     .1     .2     .0     .0     .1                   .0
     0k2z5jcu3avbp      .46     .0                   .0           6.5     .2     .0                   .1     .0            .1
     5wgtm9a49wqs8      .45     .1     .0            .1     .0    5.7     .2     .5     .0     .0            .1     .0     .0
     7fy0g7xskx8qk      .44                                 .0    6.0     .2     .3     .0     .0     .0     .0                   .0
     fs8t7kaswatg4      .38     .1            .0     .0     .1    4.5     .8     .1     .0     .0     .0     .0     .0     .0

   4 0prbtzvy9sc37     2.20     .1     .1     .2     .2     .1   28.8    1.2    1.4     .2     .0     .2     .1     .1     .2     .1
                       2.16    1.4    2.3    2.3    2.2    2.8    2.1    2.0    2.1    2.5    1.6    2.1    2.2    2.6    2.1    1.6
     cqj09f524t3tf     1.87     .8     .7    1.0     .8    1.0   11.5    3.4    4.1     .7     .4     .9     .5     .7     .8     .5
     gztmhrbq3tykf      .96                                                     1.9    2.0    2.0    1.9    2.0    2.0    1.9     .8
     5kur8u3rv75gf      .74     .2     .1     .3     .3     .3    5.2    1.2    1.6     .3     .2     .3     .2     .3     .3     .2
     3668h8yzbctvc      .53     .1     .0     .1     .0     .1    6.4     .4     .6     .1     .0     .1     .0     .1     .0     .1
     3z5qbkz7wvbf3      .52     .1     .0     .1            .0    6.6     .3     .4     .0     .0     .1     .1     .0     .1     .0
     dk7ydgc137732      .45     .1     .1     .1     .1     .1    4.2     .6     .7     .1     .1     .2     .2     .1     .1     .1
     7fy0g7xskx8qk      .44     .0     .1     .0     .0     .1    5.5     .1     .6     .0     .0            .0     .0     .0     .0
     afjdhg2qx7st5      .44     .0     .0     .0                  6.0     .2     .2     .0     .0                   .0     .1     .0
     bkj5jjp5g0ukj      .43     .2     .0     .1     .1     .1    3.8     .9     .7     .1     .1     .2     .1     .0     .1     .1
     fs8t7kaswatg4      .42     .1     .0     .0     .0     .0    4.3    1.4     .3     .0     .0     .1     .0     .0     .0     .0
     5wgtm9a49wqs8      .39     .1     .0     .1     .0           4.8     .2     .6            .0     .0     .0     .0            .0
     0k2z5jcu3avbp      .37     .0     .0     .0     .1     .1    4.9     .3     .0     .0            .0     .0            .1     .0

## breakup by module

                                    Average
INST MODULE                           Count    T_1    T_2    T_3    T_4    T_5    T_6    T_7    T_8    T_9   T_10   T_11   T_12   T_13   T_14   T_15
---- ----------------------------- -------- ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------
   3 JDBC Thin Client                 23.92   11.1   11.1   16.4   15.4   14.6  158.9   22.5   24.1   13.3    8.7   11.6    9.4   14.6   16.1    7.4
     oracle@dbserver.atlanta.ga.us      .30     .3     .1     .3     .4     .4     .2     .2     .3     .5     .2     .3     .2     .4     .4     .2
     rmworkerprocess@clpv0448 (TNS      .17     .2     .2     .1     .2     .2     .2     .2     .3     .1     .2     .1     .2     .2     .1     .1
     oracle@dbserver.atlanta.ga.us      .16     .1     .1     .2     .2     .2     .6     .2     .2     .1     .1     .1     .1     .1     .2     .1
     oracle@dbserver.atlanta.ga.us      .15     .2     .1     .1     .1     .1     .1     .0     .6     .2     .1     .1     .1     .1     .1     .1
     oracle@dbserver.atlanta.ga.us      .10     .1     .1     .1     .2     .1     .1     .1     .1     .1     .1     .1     .1     .1     .2     .1

   4 JDBC Thin Client                 31.87    8.9    7.9   10.9   11.4   12.2  256.2   39.6   51.4   11.6    8.2   13.7    9.6   12.3   12.1    6.9
     someprocess@someserver (TNS        .95     .6     .4     .7     .6     .9    2.5    1.5    2.5     .7     .5     .5     .6     .8    1.0     .4
     oracle@dbserver.atlanta.ga.us      .30     .2     .3     .3     .4     .4     .3     .3     .2     .4     .2     .3     .2     .5     .3     .3
     oracle@dbserver.atlanta.ga.us      .10     .1     .1     .1     .1     .1     .1     .0     .1     .1     .0     .1     .1     .1     .1     .0
     oracle@dbserver.atlanta.ga.us      .10     .1     .1     .2     .1     .1     .1     .2     .2     .1     .1     .1     .1     .1     .1     .0
     oracle@dbserver.atlanta.ga.us      .07     .1     .1     .1     .1     .1     .1     .1     .1     .1     .1     .1     .1     .1     .1     .0
     MMON_SLAVE                         .05                                        .8
     emagent_SQL_rac_database           .03                                                                                         .2     .2

in this case, the module and sql information is not very useful as the root cause was not a specific sql or module behaving badly.

running bgtop.sql on this DB would have given a better view for LMSn processes (which handle the global cache traffic), but I did not do it that time.

Here is a sample output from a different timeframe:

@bgtop
Process States in last 15 minutes

                                    Average
INST Process State                    Count    T_1    T_2    T_3    T_4    T_5    T_6    T_7    T_8    T_9   T_10   T_11   T_12   T_13   T_14   T_15
---- ----------------------------- -------- ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------
   3 Backup: MML query backup piec      .51     .9     .8     .9     .9     .9     .8     .9     .8     .7
   3 CPU                                .39     .6     .4     .7     .4     .3     .2     .4     .5     .3     .3     .4     .4     .2     .3     .2
   3 log file parallel write            .06     .1     .1     .1     .1     .1     .1     .1     .0     .0     .1     .0     .1     .1     .1     .0
   3 gcs log flush sync                 .04     .2     .0     .1     .0     .0     .0            .0            .1            .1     .1     .0
   3 log file sequential read           .02                   .2                                                      .0
   3 Disk file Mirror Read              .01                   .0     .0     .0     .0                          .0                   .0            .0
   3 Streams AQ: qmn coordinator w      .01                                                      .1
   3 control file sequential read       .01     .0            .1                   .0                          .0            .0
   3 flashback log file write           .01                   .0                          .0                   .0                                 .0
   3 db file parallel write             .01     .0     .0                                                             .0     .0            .0     .0
   3 LNS wait on SENDREQ                .01     .1            .0     .0            .0            .0     .0     .0     .0                   .0
   4 CPU                                .33     .4     .2     .4     .3     .1     .3     .3     .3     .3     .5     .6     .3     .3     .4     .2
   4 log file parallel write            .05     .1     .1     .1     .1     .0     .1     .1     .0     .1     .1     .0     .1     .0     .0     .0
   4 db file parallel write             .03     .1            .0                          .0     .0     .0     .0     .1            .1     .0     .1
   4 flashback log file write           .02     .0            .0            .0     .0     .0            .0     .0     .0     .0     .0            .0
   4 gcs log flush sync                 .01     .0            .0     .0     .0     .0            .0     .0     .1
   4 LNS wait on SENDREQ                .01     .1                   .0            .0     .0     .0     .0     .0                          .0
   4 libcache interrupt action by       .01                   .0                          .0                   .0
   4 control file sequential read       .01                   .1                          .0
   4 LGWR wait for redo copy            .01     .0            .0     .0                          .0                   .0     .0
   4 enq: IV -  contention              .01     .0            .0     .0     .0            .0     .0     .0     .0            .0                   .0
   4 Streams AQ: qmn coordinator w      .01                                                      .1

                    Average
INST SQL_ID           Count    T_1    T_2    T_3    T_4    T_5    T_6    T_7    T_8    T_9   T_10   T_11   T_12   T_13   T_14   T_15
---- ------------- -------- ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------
   3                   1.08    1.8    1.4    1.9    1.4    1.3    1.2    1.3    1.5    1.1     .5     .5     .6     .5     .5     .3
   4                    .50     .7     .3     .7     .4     .2     .4     .5     .6     .5     .8     .7     .4     .4     .5     .3

            Average
INST PNAME    Count    T_1    T_2    T_3    T_4    T_5    T_6    T_7    T_8    T_9   T_10   T_11   T_12   T_13   T_14   T_15
---- ----- -------- ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------
   3            .51     .9     .8     .9     .9     .9     .8     .9     .8     .7
   3 LGWR       .14     .2     .2     .2     .2     .2     .1     .2     .2     .1     .1     .1     .1     .2     .2     .1
   4 LGWR       .13     .2     .2     .2     .2     .1     .2     .1     .2     .1     .1     .1     .2     .1     .1     .1
   3 DIA0       .09     .1     .1     .1     .1     .1     .1     .1     .1     .1     .1     .1     .1     .1     .1     .0
   4 DIA0       .06     .1     .1     .1     .1     .0     .1     .1     .1     .1     .0     .1     .1     .1     .1     .1
   3 LMS0       .03     .0     .0     .0     .0            .0            .1     .0     .0     .0     .1     .1            .0
   4 LCK0       .03     .1            .1     .0     .0            .1     .0     .0     .1            .0            .0     .0
   3 LMS4       .03     .0     .1     .0     .0            .0     .0     .0     .1     .0            .0     .0     .1
   3 LMS2       .03     .1     .0     .1     .0     .0     .0     .0     .1     .0     .0     .0     .1     .1            .0
   3 LMS1       .03     .1     .1     .0     .0     .0            .0     .0     .0     .1                   .0     .0
   3 ARC1       .02                   .3
   4 RVWR       .02     .0            .0            .0     .0     .0            .0     .0     .0     .0     .0            .0
   4 LMS4       .02     .1                   .0     .0     .0     .0            .0     .1     .0     .0     .0            .0
   4 LMS2       .02                   .1     .0     .0     .0                   .1     .0     .1     .0     .0     .0
   4 LMS1       .02     .0            .0     .0            .0     .1     .0     .0     .1     .1                   .0
   4 LMS0       .02            .0     .1     .1            .0            .0     .0     .0     .0            .0     .0
   3 LMS3       .02     .1     .0     .0     .0            .0            .0     .0     .0     .0            .0
   3 CKPT       .02     .1            .1                   .1                                 .0                   .0
   3 DBWB       .01            .0                                               .0            .0     .0                   .0
   3 NSA5       .01     .0            .0     .0                                 .0            .0                   .0
   3 QMNC       .01                                                      .1
   3 RVWR       .01                   .0            .0            .0                   .0                                 .0
   4 CKPT       .01                   .1                          .0                                        .0
   4 DBW0       .01     .0            .0                                        .0     .0     .0            .0     .0
   4 DBW1       .01     .0     .0     .0                                        .0     .0     .0            .0     .0

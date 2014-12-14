This page lists the tags (releases) on the hpss-crawler project and
the features associated with each one in reverse chronological order.
The FUTURES stanza at the top lists planned features and bugs that are
being worked on.

At the end of this file is a list of items from a code review
conducted in the summer of 2014.

Pending items are marked with a hyphen [-].
Completed items are marked with a plus [+].


FUTURES
 - [-] code review 2014.06: address recommendations from the [code review](#cr)

 - [-] Document the rpt plugin

 - [-] tcc: in status report, show the cumulative total for files
   checked, correct, and errors, not just the count since the last
   report

 - [-] Tests for interactive commands and options

 - [-] Track the type of checksum stored for each file (hashlist -a <filename>)

 - [-] cv: Ability to select random file segments and checksum those

 - [-] management dashboard

 - [-] Consolidated list of successful and failed operations (could be a view
   across multiple tables).

 - [-] DIVT-style plugin

 - [-] init.d support for hpssic

 - [-] Command for copying checksum (cv copy_checksums) s stored in UDA
   into HPSSIC database.

 - [-] Document the exception limit config parameters

 - [-] Document how quiet_time works and is specified

 - [-] Document (in sample config, refman, and uguide) that trailing comments in
   config file cause breakage

 - [-] Support hpssic logging to syslog rather than to a dedicated file

 - [-] Support hpssic test logging to syslog?

 - [-] tcc interactive needs to support querying file objects 1) by nsobject id
   range, 2) by date range (creation, mod, access), 3) by path

 - [-] Interactive alert generation

 - [-] Generic alert generation, so each plugin can be configured to generate
   alerts or not

 - [-] Subscription-based e-mail reports in rpt. I.e., each interested
   admin should be able to get report e-mails generated on their
   desired schedule. So Stan may want a daily report while Quinn may
   want one every hour.

2014.1211
 - [+] cv: Add config option reset_access_time. If this is True, before
   hashcreate or hashverify, we will store the file's access time and
   use touch to restore it after the hash operation. Otherwise, we
   leave access time alone.

 - [+] proper memoization/caching where needed

 - [+] TCC uses the CrawlDBI interface for DB2

 - [+] Integration of nosetests and testhelp.LoggingTestSuite so that
   tests are logged to crawl_test.log. (At this point, we are using
   py.test in preference to nose, however, we have implemented test
   logging so we are storing a record of test outcomes each time tests
   are run.)

 - [+] 10: Document the operation and data used in Checkable.py:fdparse().

 - [+] 12: crawl.cfg.sample -- Document exitpath.

 - [+] 20.c: For CrawlDBI.DBI, when dbtype="hpss", also require dbname to be
   specified. Allowed values will be "cfg" or "sub", which will be mapped to
   "hcfg" and "hsubsys1" in the configuration.

 - [+] 47) In testhelp.py, deprecate expectVSgot() in favor of
          HelpedTestCase.expected() (however, expected() will need some beefing
          up to handle lists as well as strings. [fixed in 2014.1211]

2014.1112
 - [+] 46) Comment LoggingTestSuite, and get test logging working. I think I may
          be able to make test logging work by overriding TestResult.stopTest().

....Class LoggingTestSuite was superceded by functionality in py.test,
....which made logging much simpler

....[fixed in 2014.1112]


2014.1009
 - [+] (12) crawl.cfg.sample -- Document exitpath. [fixed in 2014.1009]


2014.0915
 - [+] 3: CrawlDBI.py: typo on 359 and 695 comment Build and run the select
   statement (should be delete, fixed in 2014.0915)

 - [+] 7: Connection issues: remove hard coding of database names in
   mpra*.py -- all database names must be handled through the configuration

 - [+] 11: crawl.cfg.sample -- database sections: Rename section 'db2' as
   'dbi-hpss'. Rename section 'dbi' as 'dbi-crawler'.

 - [+] 20.b: Always require calls to CrawlDBI.DBI() to specify dbtype of either
   "hpss" or "crawler" (currently the allowed values are "db2", or the
   argument is omitted, indicating we should use "mysql" or "sqlite" as
   specified by the [dbi] section of the config file. However, it would be
   better to specify the purpose of the database rather than the specific
   database engine), and as Vicky points out, it would be better to always
   specify the dbtype rather than depending on an invisible default.

 - [+] 20.e) Refactor the code in the CrawlDBI.DBI() constructor that sets cfg,
     dbtype, dbname, and tbl_prefix to make it clearer. [fixed in 2014.0915]

 - [+] 20.f) Rename section "db2" to "dbi-hpss" (Note that in calls to
     CrawlDBI.DBI(), dbtype will be "hpss" to access this configuration
     section). [fixed in 2014.0915, duplicate of item 11]
   
 - [+] 20.g) Rename section "dbi" to "dbi-crawl" (Note that in calls to
     CrawlDBI.DBI(), dbtype will be "crawler" to access this configuration
     section). [fixed in 2014.0915]

 - [+] 23) Add error handling in CrawlDBI.DBIsqlite.table_exists() for the case
     where more than one row is found for a table. [fixed in 2014.0915]
   
 - [+] 24) In CrawlDBI.DBIdb2.insert() rather than sometimes preparing the
          statement and sometimes using execute immediate, always do the
          prepare step. This will allow the database to optimize the
          operation. This may apply to mysql and sqlite as well. [fixed in
          2014.0915]

 - [+] 29) Elimiinate hardcoded host and subsystem names. [fixed in 2014.0915]

 - [+] (31) Use class DBIdb2 for db access in mpra_lib.py [fixed in 2014.0915]

 - [+] 34) mpra_lib.py:age_report -- variable end could be None in an arithmetic
        context, which will break stuff. Fix it. [fixed in 2014.0915]

 - [+] 40) Eliminate tccp_sql() in tcc.py. Make tcc and mpra use DBIdb2
          rather than rolling their own db access. Eliminate function
          query(). [fixed in 2014.0915]

 - [+] 41) In tcc.py, make tccp_bfid, tccp_bfts, tccp_selbf work properly,
        eliminate the --db option. The specific db name should come from the
        configuration. [fixed in 2014.0915]

 - [+] 44) Remove tcc.py:hpss_password() [fixed in 2014.0915]

 - [+] 45) Remove tcc.py:hpss_userpass() [fixed in 2014.0915]

   
2014.0908
 - [+] Interactive crawl function for base64 encoding and decoding passwords.

 - [+] cv: Multiple dimension support (add at least one by next time)

 - [+] cv: log reasons for skipping files so we can see them

 - [+] cv: tape id capture

 - [+] Update CrawlDaemon.fire_plugins() to return value consistent with
     keep_going rather than reversed, and document what True and False
     return values mean in fire_plugins
 
 - [+] 20.c) For CrawlDBI.DBI, when dbtype="hpss", also require dbname to be
    specified. Allowed values will be "cfg" or "sub", which will be mapped to
    "hcfg" and "hsubsys1" in the configuration. [fixed in 2014.0908]

 - [+] 48) Move touch() and write_file() to util.py and make sure all the
        callers use the right ones. [fixed in 2014.0908]

2014.0618  (devel, master)
 - [+] mpra: Make mpra take small bites, handle only a few records at a time

 - [+] rpt: If a plugin's tables don't exist, omit that part of the report
     to avoid crashing from trying to read a non-existent table

 - [+] rpt: cv population not being counted right

 - [+] cv: fix COS parsing error

 - [+] mpra: Look for/report expired purge locks

 - [+] mpra: Improved time marks and age handling for mpra reports

 - [+] rpt: Complete report in rpt output

 - [+] mpra: Record MPRA events by time

 - [+] Mechanism for archiving log files on the fly.

 - [+] Tests for util.epoch()

 - [+] Integration with nosetests

2014.0604-0-gf6ee37d
 - [+] rpt plugin

 - [+] Quiet time support

 - [+] Enforce INNODB storage engine in MySQL with autocommit turned on

 - [+] Compatibility with nosetests

 - [+] Record TCC events by time

 - [+] KEEPFILES environment variable

2014.0415-5-g5616371
 - [+] Exception limit configuration parameters (give_up_yet())

 - [+] Simplified exception tests ("except AssertionError" not needed)

2014.0411-0-g243602d
 - [+] Unified source file naming/architectural refactoring

 - [+] Tolerate empty pid file

 - [+] Common simplug routine in crawl_lib.py

 - [+] crawl_setup script to initialize symlinks to the interactive commands

2014.0409-0-g2dcaf6e
 - [+] Logging managed in CrawlConfig rather than util, with tests

 - [+] tcc: Periodic check of max nsobject id in DB2

 - [+] tcc: Plugin simulation routine

2014.0403-0-g10151e5
 - [+] Migration/Purge Record Ager (mpra) plugin

 - [+] Allow multiple data roots

 - [+] Consolidated and contextified pid file, with tests for make_pidfile()

 - [+] Better detection and handling of hsi errors

 - [+] TCC handles just a few records at a time

 - [+] New configuration section [env], with tests

 - [+] CrawlConfig.to_seconds() (tests?)

 - [+] DB2 support in CrawlDBI, with tests

 - [+] util.hostname(), with tests

 - [+] util.ymdhms() and util.epoch()

2014.0212-0-g60a5ebb
 - [+] Checkable objects can be dirty (i.e., have been changed since being loaded
     from the db) and in_db (or not)

 - [+] Failure tracking in cv

 - [+] Groupby support in CrawlDBI.select(), with tests

 - [+] Complain about quoted placeholders in SQL statements, with test

 - [+] cvtool added

 - [+] customized hsi launch script

 - [+] tcc: add zreport

2014.0131-deploy
 - [+] Alerts (log, e-mail, external program)

 - [+] Checksum Verifier (cv) plugin

 - [+] Configuration support

 - [+] Database interfaces (sqlite, mysql)

 - [+] Plugin support

 - [+] Dimension class

 - [+] Documentation: README, Reference Manual, User Guide

 - [+] Sample configuration

 - [+] Environment setup

 - [+] Monkey-patch-based testing for e-mail Alerts

 - [+] Support for hsi

 - [+] Tape Copy Checker (tcc) plugin

 - [+] Unit tests

2013.0902-init
 - [+] Empty repo. This is where the project started.

<a name="cr"></a>
Code Review (2014.06) Recommendations
    (Numbers correspond with recommendations from the Code Review Report)

 - [-] 1. Report name and sampsize in `Dimension.__repr__()`

 - [-] 2. Rather than hardcoding umask on line 76 of daemon.py, allow user
   to control it through the config file. The current hardcoded value
   results in a pid file with permission 666, allowing anyone to delete or
   change it.

 - [+] 3. CrawlDBI.py: typo on 359 and 695 comment Build and run the select
   statement (should be delete) [fixed in 2014.0915]

 - [-] 4. CrawlDBI.py: Guard against the possibility of sql injection attacks. 

 - [-] 5) hpss.py: self.xobj.logfile = open("hsi.out", 'a'). File is opened and
   never closed.

 - [-] 6) crawl.py: When orphan pid files are left behind (e.g., because of a
   machine crash or reboot), subsequent runs of the crawler should
   either report the full pid file path to make it easy to remove, or,
   if the crawler can tell that the old process is no longer running,
   go ahead and clean up itself (with a report written to the log
   file). We could require the admin to say 'crawl start --cleanup' to
   confirm that old pid files should be removed.

 - 7) Connection issues
      - [-] document that passwords in config files must be base64 encoded.
      - [-] document that port numbers in config files must match listen
        port values on the server machine
      - [+] remove hard coding of database names in mpra*.py -- all database
        names must be managed through the configuration (fixed in 2014.0915)

 - [-] 8) Alert.py: comment mentions AlertTest.py, which has been renamed
   test/test_Alert.py.

 - [-] 9.a) Document that Checkable.py is only called by the cv (checksum
   verifier) plugin.

 - [-] 9.b) Add a field to table checkables to track whether the file's
   checksum already existed or the crawler created it. This will be a
   timestamp field. If it's 0, the checksum was already created when
   the crawler first looked. Otherwise, the crawler will record the
   current time when it creates the checksum.

 - [-] 10) Document the operation and data used in
     Checkable.py:fdparse().
   
 - [+] 11) crawl.cfg.sample -- database sections: Rename section 'db2' as
     'dbi-hpss'. Rename section 'dbi' as 'dbi-crawler'. [fixed in 2014.0915]
   
 - [+] 12) crawl.cfg.sample -- Document exitpath. [fixed in 2014.1009]

 - [-] 13) crawl.cfg.sample -- Update the sample config file with a complete
   set of allowed values and comments to explain them.

 - [-] 14) In sample config, document 
    - [DEFAULT] section
    - [DEFAULT] root value
    - [cv] dataroot value
    - `[di_alerts] (or remove)`
    - the difference between '[crawler] notify-e-mail', '[rpt]
      recipients', and '[alerts] email'
    - [dbi] dbtype (correct comment "# database type. Can be 'sqlite',
      'mysql', or 'db2'" -- dbtype may not be "db2" in the [dbi] section )

 - [+] 15) crawl.py (and other modules) use optparse. Python documentation
   says optparse is deprecated in favor of argparse as of Python 2.7.

.....The reason for continuing to use optparse is because we want to stay
.....compatible with Python 2.6 for now because it's still in heavy use.
.....Python 2.6 is the one yum installs by default on our Linux boxes.

 - [-] 16) crawl.py: piddir location should be in config file, not hardcoded.

 - [-] 17) sys._getframe() is used. Could it be replaced by using the Python
   inspect module?

 - [-] 18) CrawlConfig.py: get_time(), get_size(): decide what should
   happen if get_time() (or get_size()) is called on a non-time (or
   non-size) configuration field and implement appropriate error handling.

 - [-] 19) CrawlConfig.py:get_logger() -- Clarify the interface to
   util.set_logger() so we don't have to delete arguments from get_logger's
   inputs.

 - [-] 20.a) Always get tbl_prefix from the configuration, even for DB2
   database, rather than hardcoding the schema name as 'HPSS' (in
   CrawlDBI.py, tcc_lib.py).

 - [+] 20.b) Always require calls to CrawlDBI.DBI() to specify dbtype of
    either "hpss" or "crawler" (currently the allowed values are "db2", or
    the argument is omitted, indicating we should use "mysql" or "sqlite"
    as specified by the [dbi] section of the config file. However, it would
    be better to specify the purpose of the database rather than the
    specific database engine), and as Vicky points out, it would be better
    to always specify the dbtype rather than depending on an invisible
    default. [fixed in 2014.0915]
 
 - [+] 20.c) For CrawlDBI.DBI, when dbtype="hpss", also require dbname to be
    specified. Allowed values will be "cfg" or "sub", which will be mapped to
    "hcfg" and "hsubsys1" in the configuration. [fixed in 2014.0908]

 - [-] 20.d) Some sites have more than one subsystem. For those, there has to be
   a way for the "sub" configuration option to map to multiple database names
   (e.g., "subsys1", "subsys2", etc.)

 - [+] 20.e) Refactor the code in the CrawlDBI.DBI() constructor that sets cfg,
     dbtype, dbname, and tbl_prefix to make it clearer. [fixed in 2014.0915]
   
 - [+] 20.f) Rename section "db2" to "dbi-hpss" (Note that in calls to
     CrawlDBI.DBI(), dbtype will be "hpss" to access this configuration
     section). [fixed in 2014.0915, duplicate of item 11]
   
 - [+] 20.g) Rename section "dbi" to "dbi-crawl" (Note that in calls to
     CrawlDBI.DBI(), dbtype will be "crawler" to access this configuration
     section). [fixed in 2014.0915]
   
 - [+] 21) RESOLVED -- Make dbname required when dbtype="hpss". [duplicate
   of 20.c, fixed in 2014.0908]
   
 - [+] 22) Correct comments on lines 359, 693 to describe the routine
     accurately as "delete" rather than "select" [duplicate of item 3,
     fixed in 2014.0915]

 - [+] 23) Add error handling in CrawlDBI.DBIsqlite.table_exists() for the case
     where more than one row is found for a table. [fixed in 2014.0915]
   
 - [+] 24) In CrawlDBI.DBIdb2.insert() rather than sometimes preparing the
          statement and sometimes using execute immediate, always do the
          prepare step. This will allow the database to optimize the
          operation. This may apply to mysql and sqlite as well. [fixed in
          2014.0915]

 - [-] 25) Ensure all functions have a prolog describing what it does.

 - [-] 26) Remove hexstr(), hexstr_uq() from tcc_lib.py and make sure all the
        callers use the version in CrawlDBI.py

 - [-] 27) Explanation that hashdelete is only called in unit tests.

 - [-] 28) Document the hsi wrapper, any changes needed to it at install time,
        and the fact that it may connect to the production HPSS system.

 - [+] 29) Elimiinate hardcoded host and subsystem names. [fixed in 2014.0915]

 - [-] 30) mpra.py.mpra_purge_recs does not appear to be working. This
     is because of a bug in HPSS that changes the record creation time
     in purge records. [see bug 4172, item 32 below]

 - [+] 31) Use class DBIdb2 for db access in mpra_lib.py [fixed in 2014.0915]

 - [-] 32) mpra_lib.py:age -- Add a "bug 4172" flag that will disable checking of
        purge records until bug 4172 is fixed. At that point, turning off or
        removing the flag from the config file should allow purge record
        checking again.

 - [+] 33) Eliminate hardcoded host and subsystem names in mpra_lib.py
   [dup of 29, fixed in 2014.0915]

 - [+] 34) mpra_lib.py:age_report -- variable end could be None in an arithmetic
        context, which will break stuff. Fix it. [fixed in 2014.0915]

 - [-] 35) Document the crawler database schema

 - [+] 36) mpra_lib.py:xplocks -- Eliminate hardcoded host and subsystem
   names [fixed in 2014.0915, dup of 29]

 - [-] 37) mpra_lib.py:xplocks -- lock_duration should come from HPSS table
        HPSS.PURGEPOL as a number of minutes

 - [-] 38) In the Reference Manual, explain ibm-db, pip, and the purpose of each
        step in the install instructions.

 - [-] 39) Bring the RefMan up to date with regard to all the subfunctions
        of the interactive tools.

 - [+] 40) Eliminate tccp_sql() in tcc.py. Make tcc and mpra use DBIdb2
          rather than rolling their own db access. Eliminate function
          query(). [fixed in 2014.0915]

 - [+] 41) In tcc.py, make tccp_bfid, tccp_bfts, tccp_selbf work properly,
        eliminate the --db option. The specific db name should come from the
        configuration. [fixed in 2014.0915]

 - [-] 42) Eliminate references to ibm_db_dbi or document it.

 - [-] 43) Push tcc.py:copies_by_file() down into tcc_lib.py.

 - [+] 44) Remove tcc.py:hpss_password() [fixed in 2014.0915]

 - [+] 45) Remove tcc.py:hpss_userpass() [fixed in 2014.0915]

 - [+] 46) Comment LoggingTestSuite, and get test logging working. I think I may
          be able to make test logging work by overriding TestResult.stopTest().

....Class LoggingTestSuite was superceded by functionality in py.test,
....which made logging much simpler

....[fixed in 2014.1112]

 - [+] 47) In testhelp.py, deprecate expectVSgot() in favor of
          HelpedTestCase.expected() (however, expected() will need some beefing
          up to handle lists as well as strings. [fixed in 2014.1211]

 - [+] 48) Move touch() and write_file() to util.py and make sure all the
        callers use the right ones. [fixed in 2014.0908]

 - [-] 49) Document util.py:line_quote() with the information that print()
        provides a final newline so the routine itself doesn't have to.

 - [+] 50) Update util.py:setup_logging() to treat the list of file
        handlers like a list rather than assuming the handler we need to
        destroy is always in the 0th element. [fixed in 2014.1112]

 - [-] 51) Correct the function prologs for
        plugins/tcc_plugin.py:{get_next_nsobj_id|record_check_ids} -- the
        first says that it creates the table if needed but it doesn't.
        record_check_ids() does.

 - [+] 52) RESOLVED -- question about wrapping of nsobject ids

 - [-] 53) Eliminate hardcoding

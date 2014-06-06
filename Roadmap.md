This page lists the tags on the hpss-crawler project and the features
associated with each one in revers chronological order. The FUTURES
stanza at the top lists planned features and bugs that are being
worked on.

FUTURES
 - rpt: If a plugin's tables don't exist, omit that part of the report
   to avoid crashing from trying to read a non-existent table
 - rpt: cv population not being counted right
 - cv: fix COS parsing error
 - Update CrawlDaemon.fire_plugins() to return value consistent with keep_going
   rather than reversed, and document what True and False return values mean in
   fire_plugins
 - Document the rpt plugin
 - Complete report in rpt output
 - Record MPRA events by time
 - Make mpra take small bites, handle only a few records at a time
 - Consolidated list of successful and failed operations (could be a view
   across multiple tables).
 - Interactive crawl function for base64 encoding and decoding passwords.
 - Mechanism for archiving log files on the fly.
 - init.d support for hpssic
 - Command for copying checksums stored in UDA into HPSSIC database.
 - TCC uses the CrawlDBI interface for DB2
 - Tests for util.epoch()
 - Integration with nosetests
 - Integration of nosetests and testhelp.LoggingTestSuite so that tests are
   logged to crawl_test.log
 - Document the exception limit config parameters
 - Document how quiet_time works and is specified
 - Document (in sample config, refman, and uguide) that trailing comments in
   config file cause breakage
 - Support hpssic logging to syslog rather than to a dedicated file
 - Support hpssic test logging to syslog?
 - tcc interactive needs to support querying file objects 1) by nsobject id
   range, 2) by date range (creation, mod, access), 3) by path
 - Interactive alert generation
 - Generic alert generation, so each plugin can be configured to generate
   alerts or not
 - Multiple dimension support

2014.0604-0-gf6ee37d (devel, master)
 - rpt plugin
 - Quiet time support
 - Enforce INNODB storage engine in MySQL with autocommit turned on
 - Compatibility with nosetests
 - Record TCC events by time
 - KEEPFILES environment variable

2014.0415-5-g5616371
 - Exception limit configuration parameters (give_up_yet())
 - Simplified exception tests ("except AssertionError" not needed)

2014.0411-0-g243602d
 - Unified source file naming/architectural refactoring
 - Tolerate empty pid file
 - Common simplug routine in crawl_lib.py
 - crawl_setup script to initialize symlinks to the interactive commands

2014.0409-0-g2dcaf6e
 - Logging managed in CrawlConfig rather than util, with tests
 - tcc: Periodic check of max nsobject id in DB2
 - tcc: Plugin simulation routine

2014.0403-0-g10151e5
 - Migration/Purge Record Ager (mpra) plugin
 - Allow multiple data roots
 - Consolidated and contextified pid file, with tests for make_pidfile()
 - Better detection and handling of hsi errors
 - TCC handles just a few records at a time
 - New configuration section [env], with tests
 - CrawlConfig.to_seconds() (tests?)
 - DB2 support in CrawlDBI, with tests
 - util.hostname(), with tests
 - util.ymdhms() and util.epoch()

2014.0212-0-g60a5ebb
 - Checkable objects can be dirty (i.e., have been changed since being loaded
   from the db) and in_db (or not)
 - Failure tracking in cv
 - Groupby support in CrawlDBI.select(), with tests
 - Complain about quoted placeholders in SQL statements, with test
 - cvtool added
 - customized hsi launch script
 - tcc: add zreport

2014.0131-deploy
 - Alerts (log, e-mail, external program)
 - Checksum Verifier (cv) plugin
 - Configuration support
 - Database interfaces (sqlite, mysql)
 - Plugin support
 - Dimension class
 - Documentation: README, Reference Manual, User Guide
 - Sample configuration
 - Environment setup
 - Monkey-patch-based testing for e-mail Alerts
 - Support for hsi
 - Tape Copy Checker (tcc) plugin
 - Unit tests

2013.0902-init
 - Empty repo. This is where the project started.
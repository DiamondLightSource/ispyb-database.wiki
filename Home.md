Welcome to the ispyb-database wiki!

# ISPyB MX

This diagram is a work-in-progress and is intended to display the MX tables and their relationships. 
![Diagram](https://github.com/DiamondLightSource/ispyb-database/blob/master/doc/ispyb-mx.png)

[Click here](https://www.draw.io/?title=ispyb-db.png&url=https%3A%2F%2Fraw.githubusercontent.com%2Fwiki%2FDiamondLightSource%2Fispyb-database%2Fmaster%2Fdoc%2Fispyb-mx.png%3Ft%3D0#HDiamondLightSource%2Fispyb-database%2Fmaster%2Fdoc%2Fispyb-mx.html) to edit this image in a browser (?t=0 to bypass caches). Use the [Chrome App](https://chrome.google.com/webstore/detail/drawio-desktop/pebppomjfocnoigkeepgbmcifnnlndla) for native PNG+XML support.

# How to create proposals, sessions, persons and more

On the 'mysql' command line:

```sql
-- change to the ispyb schema:
USE ispyb;

-- initialise a variable, create the proposal, see the proposal you created:
SET @pid := NULL;
CALL upsert_proposal(@pid, 1, 'Development proposal', 'mx', 30000, NULL, NULL);

SELECT * FROM Proposal WHERE proposalId = @pid\G

-- init. variable, create a visit on that proposal - mx30000-1, see the resulting row:
SET @sid := NULL;
CALL upsert_session_for_proposal_code_number(@sid, 'mx', 30000, 1, NULL, '2019-03-29 10:00:00', '2019-03-29 17:00:00', 'i03', NULL, NULL, NULL, NULL, NULL, NULL, NULL, NULL);

SELECT * FROM BLSession WHERE sessionId = @sid\G

-- create a person:
SET @personId := NULL;
CALL upsert_person(@personId, NULL, 'Larson', 'Gary', 'Mr', 'gary.larson@diamond.ac.uk', NULL, 'username_or_fedid_here', NULL, NULL);

-- add that person to the session you just created:
CALL upsert_session_has_person(@sid, @personId, 'Team Leader', 0);
```

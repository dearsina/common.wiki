## Create event
```
CREATE DEFINER=`root`@`localhost` EVENT `enter_event_name_here` ON SCHEDULE EVERY 1 HOUR STARTS NOW() ON COMPLETION NOT PRESERVE ENABLE DO
   [Enter SQL code here];
```
## Ensure events are running
```
SHOW VARIABLES LIKE 'event_scheduler';
```
## Show all current events
```
SHOW EVENTS;
```
## See the code for one event
```
SHOW CREATE EVENT enter_event_name_here;
```
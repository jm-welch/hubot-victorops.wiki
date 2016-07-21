## Issue
[#11](/hubot-victorops/issues/11)

## Use cases

Will document use cases soonish.

## Testing

## Modification to adapter
Add the following in the `receiveWS` method

``` coffeescript
else if data.MESSAGE == "CONF_CALL_STATE_NOTIFY"
  @robot.logger.info msg
```

### Results
Quick notes on what's available using the above logger (redacted my numbers, but otherwise, log blocks are as received).


### CC CREATED

Created control call with subject "Test CC", inviting @jmwelch and @Ghost2

```
jbot >> [Wed Jul 20 2016 19:57:22 GMT+0000 (UTC)] INFO Received CONF_CALL_STATE_NOTIFY
[Wed Jul 20 2016 19:57:22 GMT+0000 (UTC)] INFO VO-MESSAGE:565
{
  "MESSAGE" : "CONF_CALL_STATE_NOTIFY",
  "TRANSACTION_ID" : "9ffoz7jprv.4i",
  "PAYLOAD" : {
    "CONF_CALL" : {
      "CALL_ID" : "2b820580-4eb4-11e6-9acd-07ae12a48a85",
      "INITIATOR" : "jmwelch",
      "NAME" : "Test CC",
      "DIAL_IN" : "5185561901",
      "ACCESS_CODE" : "71164057",
      "STATE" : "INITIALIZED",
      "PARTICIPANT_COUNT" : 0,
      "PARTICIPANTS" : [ ],
      "SEQUENCING" : {
        "SEQUENCE" : 54902,
        "SERVICE_TIME" : 1469044642000
      },
      "ROOM_ID" : "*",
      "TAGS" : [ "typeconfcallstatenotify" ]
    }
  }
}
```

### Joining/Leaving

#### First join

Joined from my desk phone

```
[Wed Jul 20 2016 19:58:29 GMT+0000 (UTC)] INFO VO-MESSAGE:741
{
  "MESSAGE" : "CONF_CALL_STATE_NOTIFY",
  "TRANSACTION_ID" : "546761c0-4eb4-11e6-9acd-07ae12a48a85",
  "PAYLOAD" : {
    "CONF_CALL" : {
      "CALL_ID" : "2b820580-4eb4-11e6-9acd-07ae12a48a85",
      "INITIATOR" : "jmwelch",
      "NAME" : "Test CC",
      "DIAL_IN" : "5185561901",
      "ACCESS_CODE" : "71164057",
      "STATE" : "STARTED",
      "PARTICIPANT_COUNT" : 1,
      "PARTICIPANTS" : [ {
        "ID" : 16782792,
        "PHONE_NUM" : "+1 972-my-desk",
        "LOCATION" : "",
        "USER_ID" : "jmwelch",
        "IN_CALL" : true
      } ],
      "SEQUENCING" : {
        "SEQUENCE" : 54904,
        "SERVICE_TIME" : 1469044709000
      },
      "ROOM_ID" : "*",
      "TAGS" : [ "typeconfcallstatenotify" ]
    }
  }
}
```

#### Second join

Joined from my cell phone

```
[Wed Jul 20 2016 20:00:10 GMT+0000 (UTC)] INFO VO-MESSAGE:644
{
  "MESSAGE" : "CONF_CALL_STATE_NOTIFY",
  "TRANSACTION_ID" : "90586210-4eb4-11e6-9acd-07ae12a48a85",
  "PAYLOAD" : {
    "CONF_CALL" : {
      "CALL_ID" : "2b820580-4eb4-11e6-9acd-07ae12a48a85",
      "NAME" : "Test CC",
      "STATE" : "STARTED",
      "PARTICIPANT_COUNT" : 2,
      "PARTICIPANTS" : [ {
        "ID" : 16782793,
        "PHONE_NUM" : "+1 214-my-cell",
        "LOCATION" : "",
        "USER_ID" : "jmwelch",
        "IN_CALL" : true
      } ],
      "SEQUENCING" : {
        "SEQUENCE" : 54905,
        "SERVICE_TIME" : 1469044810000
      },
      "ROOM_ID" : "*",
      "TAGS" : [ "typeconfcallstatenotify" ]
    }
  }
}
```

#### First drop

Dropped on my cell first

```
[Wed Jul 20 2016 20:00:36 GMT+0000 (UTC)] INFO VO-MESSAGE:645
{
  "MESSAGE" : "CONF_CALL_STATE_NOTIFY",
  "TRANSACTION_ID" : "9fe2cea0-4eb4-11e6-9acd-07ae12a48a85",
  "PAYLOAD" : {
    "CONF_CALL" : {
      "CALL_ID" : "2b820580-4eb4-11e6-9acd-07ae12a48a85",
      "NAME" : "Test CC",
      "STATE" : "STARTED",
      "PARTICIPANT_COUNT" : 1,
      "PARTICIPANTS" : [ {
        "ID" : 16782793,
        "PHONE_NUM" : "+1 214-my-cell",
        "LOCATION" : "",
        "USER_ID" : "jmwelch",
        "IN_CALL" : false
      } ],
      "SEQUENCING" : {
        "SEQUENCE" : 54906,
        "SERVICE_TIME" : 1469044836000
      },
      "ROOM_ID" : "*",
      "TAGS" : [ "typeconfcallstatenotify" ]
    }
  }
}
```

#### Second drop

Dropped desk phone

```
[Wed Jul 20 2016 20:02:48 GMT+0000 (UTC)] INFO VO-MESSAGE:645
{
  "MESSAGE" : "CONF_CALL_STATE_NOTIFY",
  "TRANSACTION_ID" : "ee73dff0-4eb4-11e6-9acd-07ae12a48a85",
  "PAYLOAD" : {
    "CONF_CALL" : {
      "CALL_ID" : "2b820580-4eb4-11e6-9acd-07ae12a48a85",
      "NAME" : "Test CC",
      "STATE" : "STARTED",
      "PARTICIPANT_COUNT" : 0,
      "PARTICIPANTS" : [ {
        "ID" : 16782792,
        "PHONE_NUM" : "+1 972-my-desk",
        "LOCATION" : "",
        "USER_ID" : "jmwelch",
        "IN_CALL" : false
      } ],
      "SEQUENCING" : {
        "SEQUENCE" : 54908,
        "SERVICE_TIME" : 1469044968000
      },
      "ROOM_ID" : "*",
      "TAGS" : [ "typeconfcallstatenotify" ]
    }
  }
}
```

#### END
This occurred immediately after the final member joined.

```
jbot >> [Wed Jul 20 2016 20:02:49 GMT+0000 (UTC)] INFO Received CONF_CALL_STATE_NOTIFY
[Wed Jul 20 2016 20:02:49 GMT+0000 (UTC)] INFO VO-MESSAGE:582
{
  "MESSAGE" : "CONF_CALL_STATE_NOTIFY",
  "TRANSACTION_ID" : "ee725950-4eb4-11e6-9acd-07ae12a48a85",
  "PAYLOAD" : {
    "CONF_CALL" : {
      "CALL_ID" : "2b820580-4eb4-11e6-9acd-07ae12a48a85",
      "INITIATOR" : "jmwelch",
      "NAME" : "Test CC",
      "DIAL_IN" : "5185561901",
      "ACCESS_CODE" : "71164057",
      "STATE" : "ENDED",
      "PARTICIPANT_COUNT" : 0,
      "PARTICIPANTS" : [ ],
      "SEQUENCING" : {
        "SEQUENCE" : 54909,
        "SERVICE_TIME" : 1469044968000
      },
      "ROOM_ID" : "*",
      "TAGS" : [ "typeconfcallstatenotify" ]
    }
  }
}
```

#### The timeline
![image](https://cloud.githubusercontent.com/assets/2350638/17001149/6d3668d2-4e8b-11e6-9975-e521a9b0dbff.png)


### Observations

* I didn't see the list of invitees when I initialized the CC. I'm guessing that it's not something I'll be able to see, since it doesn't show up in the timeline at all.
* Likewise, since moving folks between sub-rooms in the CC doesn't generate anything on the timeline, I'm imagining we won't be able to get that data (though having a way to store and re-access what each sub-room is being used for would be a cool use case)
* Joining from a 'known' number does list the user name in the participant block. This is good.
    * Joining from an 'unknown' number looks exactly the same, it just doesn't show the name in the participant block.
* When I joined from my cell (second join), the participants list only shows the phone that was changing, not the full list. This means that if we want to maintain a list of folks currently on a CC, we'll have to do it manually - just updating the object with the new JSON blob will overwrite existing users.


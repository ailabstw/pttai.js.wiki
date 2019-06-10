* Document: https://godoc.org/github.com/ailabstw/go-pttai
* End Points: https://github.com/ailabstw/pttai.js/blob/master/src/reducers/ServerUtils.js

# FriendListPage

```
* get key info
* get friend list
* get more friend list
* get chat summaries
* add friend
* delete friend

* _prepend friends
* _append friends
* _add new friend
* _delete friend
* clearData
```

## inner
```
* getChatSummaries(ChatIds: Array<chat_id>)
* get all key info
* preprocess set start loading
* preprocess set finish loading
```

## data

```
{
  friendList: [{
    Name:         String,
    Img:          String(base64-encoded-image),
    company:      String,
    friendID:     String,
    chatId:       String,
    FriendStatus: Number, // STATUS_ARRAY in /src/constants/Constants.js
    isUnread:     Boolean,

    Summary: {
      type:       Number, // MESSAGE_TYPE_TEXT | MESSAGE_TYPE_INVITE
      userName:   String,
      userID:     String,
      content:    String,
      updateTS:   Timestamp
    },
    joinStatus:   Number // JoinStatusPending | JoinStatusRequested | JoinStatusWaitAccepted | JoinStatusAccepted
  }],

  keyInfo: {
    userPrivateKey: String,
    deviceJoinKey: {
      URL:          String(URL),
      UpdateTS:     Timestamp,
      expirePeriod: Number // 86400
    },
    friendJoinKey: {
      URL:          String(URL),
      UpdateTS:     Timestamp,
      expirePeriod: Number // 86400
    }
  },

  isLoading:        Boolean,
  noFriend:         Boolean,
  allFriendsLoaded: Boolean
}

```
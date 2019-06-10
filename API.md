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
      friendID: String,
      Name: String,
      Img: String, // base64-encoded image
      nameCard: {
        company: String
      },
      chatId: String,
      FriendStatus: Number, // STATUS_ARRAY

      LastSeen: TimeStamp,
      ArticleCreateTS: TimeStamp,
      SummaryUpdateTS: TimeStamp,

      SummaryUserID: String,
      SummaryUserName: String,

      Summary: {
        type: Number, // MESSAGE_TYPE_TEXT | MESSAGE_TYPE_INVITE
        value: String
      },
      joinStatus: [ JoinStatusPending | JoinStatusRequested | JoinStatusWaitAccepted | JoinStatusAccepted ]
    }],

    keyInfo: { },

    isLoading: Boolean,
    noFriend: Boolean,
    allFriendsLoaded: Boolean
}
```
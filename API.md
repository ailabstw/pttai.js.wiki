* Document: https://godoc.org/github.com/ailabstw/go-pttai
* End Points: https://github.com/ailabstw/pttai.js/blob/master/src/reducers/ServerUtils.js

# FriendListPage

## methods

```
* getFriendList
* getMoreFriendList
* getKeyInfo
* clearData
* addFriend
* deleteFriend
```

## data

```
{
  myFriends: {
    offset: Number,
    lru: Object,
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
    }]
  }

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

# FriendChatPage

## methods

```
* getMessageList
* getMoreMessageList
* markChat
* clearData
* initParams
* getFriend
* postMessage
* joinBoard
* deleteFriend
```

## data

```
{
  friendId: String, // not used in neither reducer or components, just for memo
  isLoading: Boolean,
  noMessage: Boolean,
  allMessagesLoaded: Boolean,
  friendData: {
    ID: String,
    Name: String,
    Img: String(base64-encoded),
    company: String
  },
  friendMessages: {
    lru: Boolean,
    offset: Number,  // for fetch more message
    messageList: [{
      ID:        String,
      CreateTS:  TimeStamp,
      CreatorID: String,
      Status:    Number // STATUS_ARRAY in /src/constants/Constants.js
      type:      Number // MESSAGE_TYPE_TEXT | MESSAGE_TYPE_INVITE
      content:   String | Object
      // if type is MESSAGE_TYPE_TEXT
      // then content would be String
      //
      // if type is MESSAGE_TYPE_INVITE
      // then content would be Obejct, with these values:
      // {
      //   boardId:       String,
      //   isJoined:      Boolean,
      //   boardName:     String,
      //   boardJoinKey:  String,
      //   keyUpdateTS_T: String,
      //   keyExpiration: String,
      // }
      //
    }]
  }
}
```

# HubPage

## methods

```
* getBoardList
* getMoreBoards // currently not used
* clearData
* joinBoard
* addBoard
```

## data

```
{
  userInfo: {
    userId: String
    userName: String
  },
  allBoardsLoaded: Boolean,
  isLoading: Boolean,
  noBoard: Boolean,
  boardList: [
    BoardType:   Number, // BOARD_TYPE_INVALID | BOARD_TYPE_PERSONAL | BOARD_TYPE_PRIVATE,
    ID:          String,
    Status:      Number, // STATUS_ARRAY
    Title:       String,
    isUnread:    Boolean,
    CreatorID:   String,
    creatorName: String,
    updateAt:    TimeStamp,
    joinStatus:  Number // JoinStatusPending | JoinStatusRequested | JoinStatusWaitAccepted | JoinStatusAccepted
  ]
}
```

# BoardPage

## methods

```
* getBoardInfo
* setBoardName
* getArticleList
* getMoreArticles
* markBoard
* clearData
* createArticleWithAttachments
* inviteFriend
* removeMember
* deleteBoard
* leaveBoard
```

## data

```
{
  boardId:     String,
  isLoading:   Boolean,
  noArticle: Boolean,
  allArticlesLoaded: Boolean

  boardInfo: {
    ID:        String,
    BoardType: Number, // BOARD_TYPE_INVALID | BOARD_TYPE_PERSONAL | BOARD_TYPE_PRIVATE | BOARD_TYPE_PUBLIC
    CreatorID: String,
    Title:     String
  },

  boardArticles: {
    articleList: [{
      ID:              String,
      Status:          Number,
      CreatorName:     String,
      CreatorImg:      String(base64-encoded)
      responseNumber:  Number
      Title:           String,
      CommentCreateTS: TimeStamp,
      CreateTS:        TimeStamp,
      UpdateTS:        TimeStamp,
      isUnread:        Boolean,
      summary:         String(html-tag)
    }]
  }
}

```

# ArticlePage

## methods

```
getArticleInfo
getArticleContent
getCommentContent
markArticle
clearData
deleteArticle
createArticleWithAttachments
addComment
deleteComment
```

## data

```
{
  boardId:           String,
  articleId:         String,
  articleInfo: {
    ID:              String,
    Title:           String,
    CreateTS:        Timestamp,
    contentHTML:     String(HTML),
    creator: {
      id:            String,
      name:          String,
      img:           String(base64-encoded),
    }
  },
  allCommentsLoaded: Boolean,
  isCommentLoading:  Boolean,
  commentContents: {
    lru: lruCache,
    commentContentsList: [
      creatorId:    String,
      creatorName:  String,
      creatorImg:   String(base64-encoded),
      content:      String,
      createTS:     Timestamp,
      status:       Number,
      subContentId: String,
    ]
  }
}
```
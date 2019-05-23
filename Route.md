# Arch

![Arch of PTT ai Front-end](https://user-images.githubusercontent.com/6042803/58233223-04af9080-7d6e-11e9-86b1-f3c2cc940052.png)


# Page
* `/friend`
  * `/friend/:friend_id`
* `/hub`
  * `/board/:board_id`
    * `/board/:board_id/article/:article_id`

ref: `/src/Routes.js`

# Modal

## Board Related

* CreateBoardModal       
* ManageBoardModal       
* ManageBoardMemberModal 
* InviteToBoardModal     
* AddKnownBoardModal     

## Article Related

* CreateArticleModal     
* EditArticleModal       

## List-Page Related

* AddFriendModal         
* BoardActionModal       

## Setting

* SettingMenuModal       
* FriendSettingMenuModal 
* BoardSettingMenuModal  
* ArticleSettingMenuModal
* CommentSettingMenuModal

## Multi-devices (currently disabled)

* MultiDeviceModal       
* AddDeviceModal         
* AddDeviceScannerModal  

## Other

* FirstPopupModal        
* PrivacySettingModal    
* LatestPageModal        
* ShowOpLogModal         
* NameCardModal          

ref: `/src/containers/ModalContainer.js`
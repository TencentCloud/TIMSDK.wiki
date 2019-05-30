# Android IMSDK 接口变化（v2 - v3 - v4）

### 包路径调整

IMSDKv3 版本之后对包路径进行了调整，由原来的 `com.tencent` 调整为 `com.tencent.imsdk` 。例如，类 `TIMManager` 在 v2 版本时类路径为 `com.tencent.TIMManager`，而在 v3 及 v4 版本的类路径为 `com.tencent.imsdk.TIMManager`。

### 模块接口调整
相比 IMSDKv2 版本，IMSDKv3 版本进行了模块功能调整。原来的 `imsdk.jar` 只保留了基本的功能，一些高级功能分离到了相应的扩展包中。调整后原来的 `imsdk.jar` 变成了如下几个包：
> 基础功能包 —— `imsdk.jar`
> 消息扩展包 —— `imsdk_msg_ext.jar`
> 群组扩展包 —— `imsdk_group_ext.jar`
> 资料关系链扩展包 —— `imsdk_sns_ext.jar`

相比 IMSDKv3 版本，IMSDKv4 版本对模块进行了更进一步的调整，将所有的 jar 包做了合并，仅保留一个 jar 包，建议通过 AAR 方式直接引用。

同时，配合着模块功能的调整，接口也有相应的优化与调整。这里只列出名字变更或者移到其他类的接口，参数变更请参考下载好的 SDK 包中的 API Javadoc 文档。具体见下表：

|   v2类    |   v2接口  |   v3类    |   v3接口  |   v4类    |   v4接口  |
|-----------|----------|-----------|----------|-----------|----------|
|   **TIMManager** |    configOfflinePushSettings   |   **TIMManager**  |   setOfflinePushSettings  |   **TIMManager**  |   setOfflinePushSettings  |
|   **TIMManager**  |   disableCrashReport<br/><br/>setLogPrintEnable<br/><br/>setLogLevel<br/><br/>setLogListenCallbackLevel<br/><br/>setLogListener<br/><br/>setSoLibPath<br/><br/>setAccountType   |   **TIMSdkConfig**    |   enableCrashReport<br/><br/>enableLogPrint<br/><br/>setLogLevel<br/><br/>setLogCallbackLevel<br/><br/>setLogListener<br/><br/>setSoLibPath<br/><br/>setAccountType |    **TIMSdkConfig**    |  enableCrashReport 已移除<br/><br/>enableLogPrint<br/><br/>setLogLevel<br/><br/>setLogCallbackLevel<br/><br/>setLogListener<br/><br/>setSoLibPath 已移除<br/><br/>setAccountType  已移除 |
|   **TIMManager**  |   setConnectionListener<br/><br/>initFriendshipSettings<br/><br/>setGroupEventListener<br/><br/>initGroupSettings<br/><br/>setRefreshListener<br/><br/>setUploadProgressListener<br/><br/>setUserStatusListener   |   **TIMUserConfig**  |    setConnectionListener<br/><br/>setFriendshipSettings<br/><br/>setGroupEventListener<br/><br/>setGroupSettings<br/><br/>setRefreshListener<br/><br/>setUploadProgressListener<br/><br/>setUserStatusListener |   **TIMUserConfig**   |  setConnectionListener<br/><br/>setFriendshipSettings 已移除<br/><br/>setGroupEventListener<br/><br/>setGroupSettings<br/><br/>setRefreshListener<br/><br/>setUploadProgressListener<br/><br/>setUserStatusListener<br/><br/>setRecentContactNotifyEnabled 已移除<br/><br/>setStorageEnabled 已移除<br/><br/>setRecentContactEnabled 已移除<br/><br/>setFriendshipStorageEnabled 已移除<br/><br/>setGroupStorageEnabled 已移除 |
|   **TIMManager**  |   disableAutoReport<br/><br/>enableReadReceipt<br/><br/>disableRecentContact<br/><br/>disableRecentContactNotify<br/><br/>disableStorage<br/><br/>setMessageReceiptListener     |   **TIMUserConfigMsgExt** |   enableAutoReport<br/><br/>enableReadReceipt<br/><br/>enableRecentContact<br/><br/>enableRecentContactNotify<br/><br/>enableStorage<br/><br/>setMessageReceiptListener |    **TIMUserConfigMsgExt** |  enableAutoReport<br/><br/>enableReadReceipt<br/><br/>enableRecentContact 已移除<br/><br/>enableRecentContactNotify 已移除<br/><br/>enableStorage 已移除<br/><br/>setMessageReceiptListener   |
|   **TIMManager**  |   enableFriendshipStorage<br/><br/>setFriendshipProxyListener   |   **TIMUserConfigSnsExt** |   enableFriendshipStorage<br/><br/>setFriendshipProxyListener   |   **TIMFriendshipManager** |   v4版本重构了v3版本的资料与关系链，变化见附表  |
|   **TIMManager**  |   enableGroupInfoStorage<br/><br/>setGroupAssistantListener |   **TIMUserConfigGroupExt**   |   enableGroupStorage<br/><br/>setGroupAssistantListener |   **TIMUserConfig**   |       |
|   **TIMManager** |    initLogSettings<br/><br/>setGroupMemberUpdateListener<br/><br/>getConversationByIndex   |   **TIMManager**  |   已废弃  |   **TIMManager**  |   已废弃  |
|   **TIMManager**  |   deleteConversation<br/><br/>deleteConversationAndLocalMsgs<br/><br/>getConversationCount<br/><br/>getConversationList<br/><br/>initStorage<br/><br/>sendMessageToMultiUsers   |   **TIMManagerExt**  |    deleteConversation<br/><br/>deleteConversationAndLocalMsgs<br/><br/>getConversationCount<br/><br/>getConversationList<br/><br/>initStorage<br/><br/>sendMessageToMultiUsers   |   **TIMManagerExt**   |   deleteConversation<br/><br/>deleteConversationAndLocalMsgs<br/><br/>getConversationCount<br/><br/>getConversationList<br/><br/>initStorage<br/><br/>sendMessageToMultiUsers<br/><br/>getInstanceById 已移除   |
|   **TIMConversation** |   所有接口     |  **TIMConversation** |   仅保留以下接口，其他接口均由 TIMConversationExt 提供<br/><br/>getType<br/><br/>getPeer<br/><br/>sendMessage<br/><br/>sendOnlineMessage  |   **TIMConversation** |    仅保留以下接口，其他接口均由 TIMConversationExt 提供<br/><br/>getType<br/><br/>getPeer<br/><br/>sendMessage<br/><br/>sendOnlineMessage |
|   **TIMMessage**  |   getCustomInt<br/><br/>getCustomStr<br/><br/>hasGap<br/><br/>isPeerReaded<br/><br/>isRead<br/><br/>remove<br/><br/>setCustomInt<br/><br/>setCustomStr<br/><br/>convertToImportedMsg<br/><br/>setSender<br/><br/>setTimestamp     |   **TIMMessageExt**  |    getCustomInt<br/><br/>getCustomStr<br/><br/>hasGap<br/><br/>isPeerReaded<br/><br/>isRead<br/><br/>remove<br/><br/>setCustomInt<br/><br/>setCustomStr<br/><br/>convertToImportedMsg<br/><br/>setSender<br/><br/>setTimestamp |   **TIMMessageExt**   |   getCustomInt<br/><br/>getCustomStr<br/><br/>hasGap 已移除<br/><br/>isPeerReaded<br/><br/>isRead<br/><br/>remove<br/><br/>setCustomInt<br/><br/>setCustomStr<br/><br/>convertToImportedMsg<br/><br/>setSender<br/><br/>setTimestamp |
|   **TIMFileElem**<br/><br/>**TIMImageElem**<br/><br/>**TIMSoundElem** |   所有接口    |   **TIMFileElem**<br/><br/>**TIMImageElem**<br/><br/>**TIMSoundElem**<br/><br/>**TIMUgcElem** |   上传下载方式仅保留指定文件路径的方式，废弃 byte 数组方式    |   **TIMFileElem**<br/><br/>**TIMImageElem**<br/><br/>**TIMSoundElem**<br/><br/>**TIMVideoElem** |   上传下载方式仅保留指定文件路径的方式，废弃 byte 数组方式，相比 v3 版本变更 TIMUgcElem 为 TIMVideoElem    |
|   **TIMGroupManager** |   所有接口    |   **TIMGroupManager** |   仅保留以下接口，其他接口均由 TIMGroupManagerExt 提供<br/><br/>applyJoinGroup<br/><br/>createGroup<br/><br/>deleteGroup<br/><br/>quitGroup   |   **TIMGroupManager** |   仅保留以下接口，其他接口均由 TIMGroupManagerExt 提供<br/><br/>applyJoinGroup<br/><br/>createGroup<br/><br/>deleteGroup<br/><br/>quitGroup   |
|   **TIMGroupManager** |   modifyGroupAddOpt<br/><br/>modifyGroupCustomInfo<br/><br/>modifyGroupFaceUrl<br/><br/>modifyGroupIntroduction<br/><br/>modifyGroupName<br/><br/>modifyGroupNotification<br/><br/>modifyGroupSearchable<br/><br/>modifyGroupVisible    |   **TIMGroupManagerExt**  |   modifyGroupInfo    |   **TIMGroupManagerExt**   |   modifyGroupInfo<br/><br/>getGroupDetailInfo  已移除<br/><br/>getGroupPublicInfo  已移除<br/><br/>增加 getGroupInfo<br/><br/>增加 queryGroupInfo |
|   **TIMGroupManager** |   modifyGroupMemberInfoSetCustomInfo<br/><br/>modifyGroupMemberInfoSetNameCard<br/><br/>modifyGroupMemberInfoSetRole<br/><br/>modifyGroupMemberInfoSetSilence<br/><br/>ModifyReceiveMessageOpt    |   **TIMGroupManagerExt**  | modifyMemberInfo  |   **TIMGroupManagerExt**  |   modifyMemberInfo    |
|   **TIMFriendshipManager**    |   所有接口    |   **TIMFriendshipManager**    |   仅保留以下接口，其他接口均由 TIMFriendshipManagerExt 提供<br/><br/>getSelfProfile<br/><br/>getUsersProfile  |   **TIMFriendshipManager**    |   v4版本重构了v3版本的资料与关系链，变化见附表    |
|   **TIMFriendshipManager**    |   setAllowType<br/><br/>setBirthday<br/><br/>setCustomInfo<br/><br/>setFaceUrl<br/><br/>setGender<br/><br/>setLanguage<br/><br/>setLocation<br/><br/>setNickName<br/><br/>setSelfSignature    |   **TIMFriendshipManager**   |    modifyProfile   |   **TIMFriendshipManager**   |   v4版本重构了v3版本的资料与关系链，变化见附表    |
|   **TIMFriendshipManager**    |   setFriendCustom<br/><br/>setFriendRemark  | **TIMFriendshipManagerExt**   |   modifySnsProfile    |   **TIMFriendshipManager**    |   v4版本重构了v3版本的资料与关系链，变化见附表    |
|   **TIMFriendshipProxyListener**  |   所有接口    |   **TIMFriendshipProxyListener**  |   所有与好友分组相关回调及 OnProxyStatusChange 已废弃 |   **TIMFriendshipListener**   |   v4版本重构了v3版本的资料与关系链，变化见附表    |

## 附表：IMSDKv3 升级 IMSDKv4 关系链与资料接口变更
|              功能              |             v3                  |               v4                    |
| ------------------------ | ------------------------- | ---------------------------- |
| 设置自己的资料           | modifySelfProfile         | modifySelfProfile            |
| 获取自己的资料           | getSelfProfile            | getSelfProfile               |
| 在缓存中查询自己的资料   |                           | querySelfProfile             |
| 获取指定用户资料         | getUsersProfile           | getUsersProfile              |
| 在缓存中查询的资料       |                           | queryUserProfile             |
| 添加好友                 | addFriend                 | addFriend                    |
| 删除好友                 | delFriend                 | deleteFriends                |
| 修改好友                 |                           | modifyFriend                 |
| 设置好友自定义属性       | setFriendCustom           |                              |
| 设置好友备注             | setFriendRemark           |                              |
| 获取好友列表             | getFriendList             | getFriendList                |
| 增量获取好友列表         | getFriendListByPage       |                              |
| 获取指定好友资料         | getFriendsProfile         |                              |
| 响应对方好友邀请         | doResponse                | doResponse                   |
| 添加用户到黑名单         | addBlackList              | addBlackList                 |
| 把用户从黑名单中删除     | delBlackList              | deleteBlackList              |
| 获取黑名单列表           | getBlackList              | getBlackList                 |
| 通过网络获取未决请求列表 | getPendencyFromServer     | getPendencyList              |
| 未决删除                 | deletePendency            | deletePendency               |
| 未决请求已读上报         | pendencyReport            | pendencyReport               |
| 推荐好友已读上报         | recommendReport           |                              |
| 推荐好友删除             | deleteRecommend           |                              |
| 已决删除                 | deleteDecide              |                              |
| 未决请求和好友推荐拉取   | getFutureFriends          |                              |
| 按昵称信息搜索用户资料   | searchUser                |                              |
| 新建好友分组             | createFriendGroup         | createFriendGroup            |
| 删除好友分组             | deleteFriendGroup         | deleteFriendGroup            |
| 添加好友到一个好友分组   | addFriendsToFriendGroup   | addFriendsToFriendGroup      |
| 从好友分组中删除好友     | delFriendsFromFriendGroup | deleteFriendsFromFriendGroup |
| 修改好友分组的名称       | renameFriendGroup         | renameFriendGroup            |
| 获取指定的好友分组信息   | getFriendGroups           | getFriendGroups              |
| 检查指定用户的好友关系   | checkFriends              | checkFriends                 |
| 获取指定好友资料         | getFriendsProfile         |                              |
| 获取指定好友分组         | getFriendGroup            |                              |
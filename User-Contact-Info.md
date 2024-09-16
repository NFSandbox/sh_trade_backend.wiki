# What Will Contact Info Be Used For

There are two major uses of the personal contact info of a user:

## Communicate With Item Sellers

When user decided to **start a trade with item seller**. In this case, **seller of the second-hand item will gain the permission to access your contact info** in order to contact with you about more details of the trade. 

The **access permision from item seller is temporary**. Once **related trade is confirmed or cancelled**, the seller will **no longer have the rights to access your contact info**.

### About This Design

Here we prefer not to directly public the sellers contact info, which is in order to protect the privacy of the sellers. Instead in our design, when buyer start a trade with seller, the contact info of buyer is not been made public, and only visible to a very limited range of other users (currently only the seller of the item).

Also, we do not prefer to open access of seller contact info to buyer when a trade been started, this is to prevent user for abusing the trade feature to start a trade only for the access of the sellers info.

## Identity Verification And Moderation Activities

Contact info of a certain user could be used to verify the identity of this user. In some cases, website moderators may contact users using the contact info user entered if necessary.
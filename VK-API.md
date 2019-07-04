Пример использования класса, отвечающего за vk api
```java
 VkAPI vk = new VkAPI();
        // id of user
        int userID = <some id>;
        // get json
        String response = vk.getUserFriends(userID, requestArgs);
        ArrayList<VKUser> list;
        list = vk.parseFriendsJson(response);// json -> ArrayList

        // this only for result
        if (list != null)
            for (VKUser el : list)
                System.out.println(el.toString());

```
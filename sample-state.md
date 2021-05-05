```js
{
 entities: {

        users:{

              1: {
                 id: 1,
                 email: "test@gmail.com",
                 firstname: "Jam",
                 lastname: "Chi",
                 username: "pixeluser1",
                 aboutMe: "I am a person",
                 profilepic: "test/trying.png",
                 },
              5: {
                 id: 5,
                 email: "test232@gmail.com",
                 firstname: "Sam",
                 lastname: "Che",
                 username: "pixeluser3",
                 aboutMe: "I am a person or not",
                 profilepic: "test/trying2.png",
                 },
             },

    pictures:{

               1:{
                 id: 1,
                 title: "sunny day",
                 description: "I love this picture",
                 userId: 5,
                 pictureUrl: "something/shoenmt/test2.png",
                 likes: 15, // number of user liked this picture,
                 photoPrivacy: true, // this picture is public,
                 comments: "I love your picture", 
                 },  
               2:{
                 id: 2,
                 title: "rainne day",
                 description: "I have no idea what i am do with this picture",
                 userId: 1,
                 pictureUrl: "something/test3.png",
                 likes: 20, // number of user liked this picture
                 photoPrivacy: false,  // this picture is private 
                 comments: "I dont like your picture", 
                 },  
              },

     follows:{

              5:{
                 id: 5,
                 followerId: 12,
                 followeeId: 5,
                },
              6:{
                 id: 6,
                 followerId: 2,
                 followeeId: 8,
                },
              3:{
                 id: 3,
                 followerId: 1,
                 followeeId: 2,
                },
             },

   galleries:{

              1:{
                id: 1,
                title: "my first gallerie",
                description: "This gallerie is for my school",
                privateOrPublic: true,
                owerId: 5,
                },  
              5:{
                id: 5,
                title: "my gallerie",
                description: "This gallerie",
                privateOrPublic: true,
                owerId: 1,
                },  
             },
          },

       ui:{
           modal: "signin/ signip"
          },

  session:{
           currentUserId: 5
          },

   errors:{
           login: ["something went worng"],
           upload: ["upload fail. Something went worng please try again"]
          }
}
```
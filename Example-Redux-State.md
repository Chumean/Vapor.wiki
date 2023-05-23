# Example Redux State

```javascript
{
   users: {
      1: {
         id: 1,
         username: "Demo",
         email: "demo@aa.io"
      },
   },
   cart: {
       {
         userId: "1",
         gameId: [1, 2, 3, 4],
         quantity: [1, 1, 1, 2]
      },
   },
   games: {
      1: {
         id: 1,
         title: "Street Fighter 6",
         genre: "Action, Adventure",
         developer: "CAPCOM Co., Ltd",
         publisher: "CAPCOM Co., Ltd",
         franchise: "Street Fighter",
         releaseDate: "Jun 2, 2023",
         tags: "Action, 2D Fighter, Adventure, Arcade, Fighting",
         description: "Block this overhead",
         price: $59.99,      
      },
      2: {
         id: 2,
         title: "Persona 5 Royal",
         genre: "RPG",
         developer: "ATLUS",
         publisher: "SEGA",
         franchise: "Persona",
         releaseDate: "Oct 21, 2022",
         tags: "JRPG, Story Rich, Anime, Great Soundtrack",
         description: "I am thou, thou art I",
         price: $59.99,      
      },
      3: {
         id: 3,
         title: "Nier Automata",
         genre: "Action, RPG"
         developer: "Square Enix, PlatinumGames Inc.",
         publisher: "Square Enix",
         franchise: "NIER",
         releaseDate: "Mar 17, 2017",
         tags: "Great Soundtrack, Story Rich, Female Protagonist",
         description: "Funny robot shooter with a side of EXISTENTIAL CRISIS",
         price: $59.99,               
      },       
   },
   session: {
      user: {
         id: 1,
         name: 'Demo',
      },
     cart: {
         userId: "1",
         gameId: [1, 2, 3, 4],
         quantity: [1, 1, 1, 2]}
   },
   errors: [
         "Unauthorized",
         "Incorrect username/password combination",
         "Title cannot exceed 20 characters in length"
      ]
}
```
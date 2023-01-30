```javascript
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "Guest",
                email: "guest@example.com",
            }
            2: {
                id: 2,
                username: "Bob",
                email: "bob@example.com"
            }
            
        }
        games: {
            1: {
                id: 1,
                title: "Game 1",
                description: "This is the first game",
                developer: "Dev 1",
                publisher: "Pub 1",
                price: "1999", # in cents
                release_date: "2023-01-01",
                featured: true
            },
            2: {
                id: 2,
                title: "Game 2",
                description: "This is the second game",
                developer: "Dev 2",
                publisher: "Pub 2",
                price: "1499", # in cents
                release_date: "2023-01-02",
                featured: false
            },
            3: {
                id: 3,
                title: "Game 3",
                description: "This is the third game",
                developer: "Dev 3",
                publisher: "Pub 3",
                price: "3999", # in cents
                release_date: "2023-01-03",
                featured: true
            }
        }
        reviews: {
            1: {
                id: 1,
                game_id: 1,
                author_id: 1,
                title: "Nice"
                body: "Nice game, highly recommend"
            }
            2: {
                id: 2,
                game_id: 2,
                author_id: 2,
                title: "Okay"
                body: "Okay game, it could have been better"
            }
        }
    }
    ui: {
        loading: true/false
    }
    errors: {
        login: ["Invalid username or password. Try again."]
    }
    session: { 
        userId: 1
    }
}
```
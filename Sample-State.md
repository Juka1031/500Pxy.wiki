```js

entities: {
        users: {
            1: {
                id: 1,
                username: richyrich
                email: "lol@gmail.com",
                birthday: 1/1/1995
                age:26
                joined: "Jan 1st, 2020"
            2: {
                id: 2,
                username: cindyrella
                email: "disney@gmail.com",
                age:36
                joined: "Feb 31st, 2019"
            },
            3: {
                id: 3,
                username: thepooh
                email: "aamilne@gmail.com",
                birthday: 3/1/1997
                age:24
                joined: "Dec 1st, 2020"
            }
        images: {
            1: {
                id: 1,
                author_id: 2,
                title: "Glory"
                description : "Gloria"
                created_at: 1/1/2021
            },
            2: {
                id: 2,
                author_id: 3,
                title: "Honor, Hard work, Success"
                created_at: 2/1/2021
            },
            3: {
                id: 2,
                author_id: 3,
                title: "Honor, Hard work, Success"
                created_at: 1/1/2021
            }
        follows: {
            1: {
                id: 1,
                follower_id: 1,
                followed_id: 2
            },
            2: {
                id: 2,
                follower_id: 1,
                followed_id: 3
            },
            3: {
                id: 3,
                follower_id: 3,
                followed_id: 1
            }
        galleries: {
            1: {
                id: 1,
                owner_id: 1,
            },
            2: {
                id: 2,
                owner_id: 2,
            },
        }
    }
    ui: {
        modal: true/false
    },
    session: {
        currentUser: 1,
    }

```
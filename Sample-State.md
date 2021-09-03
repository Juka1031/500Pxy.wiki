```js
{
entities: {
        users: {
            1: {
                id: 1,
                username: "richyrich",
                email: "lol@gmail.com",
                birthday: 1/1/1995,
                age:26,
                joined: "Jan 1st, 2020"
            },
            2: {
                id: 2,
                username: "cindyrella",
                email: "disney@gmail.com",
                age:36,
                joined: "Feb 31st, 2019"
            },
            3: {
                id: 3,
                username: "thepooh",
                email: "aamilne@gmail.com",
                birthday: 3/1/1997,
                age:24,
                joined: "Dec 1st, 2020"
            },
        },
        images: {
            1: {
                id: 1,
                authorId: 2,
                title: "Glory",
                description : "Gloria",
                createdAt: 1/1/2021
            },
            2: {
                id: 2,
                authorId: 3,
                title: "Honor, Hard work, Success",
                createdAt: 2/1/2021
            },
            3: {
                id: 2,
                authorId: 3,
                title: "Honor, Hard work, Success",
                createdAt: 1/1/2021
            },
        },
        follows: {
            1: {
                id: 1,
                followerId: 1,
                followedId: 2
            },
            2: {
                id: 2,
                followerId: 1,
                followedId: 3
            },
            3: {
                id: 3,
                followerId: 3,
                followedId: 1
            },
        },
        galleries: {
            1: {
                id: 1,
                ownerId: 1,
            },
            2: {
                id: 2,
                ownerId: 2
            },
        }
    },
    ui: {
        modal: true/false
    },
    session: {
        currentUser: 1,
    },
    errors: {
        login: ["Wrong Username/Password combination"],
        signup: ["Username taken, Password too short"]
    }
}

```
```js
{
  entities: {
    projects: {
      1: {
        id: 1,
        title: "Moon Boots"
        description: "Boot like you're on the moon!",
        faqs: ["What are Moon Boots?", "Why would anyone want these?"],
        remaining_days: 30,
        creatorId: 2,
        backerIds: [2],
        num_likes: 1
      },
      13: {
        id: 13,
        title: "Put Your Boot in Your Mouth"
        description: "Edible boots for the modern worker",
        faqs: ["What flavors do they come in?", "Is it safe to eat boots after wearing them?"],
        remaining_days: 0
        creatorId: 15,
        backerIds: [],
        num_likes: 0,
      },
      3: {
        id: 3,
        title: "Bagel Boots"
        description: "Bagels for your boots!",
        faqs: ["Like, to wear?", "Can I get everything boots?"],
        remaining_days: 0
        creatorId: 2,
        backerIds: [15],
        num_likes: 3,
      }
    },
    users: {
      2: {
        id: 2,
        username: "bagel_moon",
        email: "itsonlyabagelmoon@compuserve.net",
        createdProjectIds: [1, 3],    
        backedProjectIds: [2], 
      },
      15: {
        id: 13,
        username: "hiking_gourmand",
        email: "ifyoudontshootityoucantbootit@netscape.com",
        createdProjectIds: [2],
        backedProjectIds: [3],   
      }
    },
    categories: {
      10: {
        id: 10,
        type: "Boot"
        projectIds: [1, 3, 13],
      },
      11: {
        id: 11,
        type: "Edible"
        projectIds: [3, 13],
      },
    },

    rewards: {
      10: {
        id: 10,
        description: "Moon Man Tier - Get 1 set of Moon Boots"
        projectId: 1,
        backerIds: [2],
        minimum_value: 25,
      },
      1: {
        id: 1,
        description: "Styling Bagel Tier - Get 13 different kinds of bagel boots"
        projectId: 3,
        backerIds: [],
        minimum_value: 500,
      },
      22: {
        id: 22,
        description: "Roughing It Tier - Get one set of edible boots, leather flavored"
        projectId: 13,
        backerIds: [2],
        minimum_value: 1,
      },
    }

    likes: {
        1: {
            id: 1,
            project_id: 1,
            user_id: 1,
        }

        2: {
            id: 2,
            project_id: 3,
            user_id: 15,
        }
    }

  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    projectForm: ["Title, description, and FAQs cannot be blank"],
    pledgeForm: ["Must pledge at least $1"]
  },
  session: { currentUserId: 15 }
}
```
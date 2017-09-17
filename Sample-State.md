    {
      entities: {
        poets: {
          1: {
            id: 1,
            name: "William Blake"
            img_url: "http://blake_portrait.jpg"
             banner_img_url: "http://blake_painting.jpg"
           }
         },
         poems: {
           11: {
             id: 11,
             title: "The Tyger"
             author_id: 1 
             lines:  [ 
           "Tyger, tyger, burning bright",
           "In the forests of the night,",
           "What immortal hand or eye",
           "Could frame thy fearful symmetry?",
           "",
           "In what distant deeps or skies",
           "Burnt the fire of thine eyes?",
           "On what wings dare he aspire?",
           "What the hand dare seize the fire?",
           "",
           "And what shoulder and what art",
           "Could twist the sinews of thy heart?",
           "And, when thy heart began to beat,",
           "What dread hand and what dread feet?",
           "",
           "What the hammer?  what the chain?",
           "In what furnace was thy brain?",
           "What the anvil? what dread grasp",
           "Dare its deadly terrors clasp?",
           "",
           "When the stars threw down their spears,",
           "And watered heaven with their tears,",
           "Did he smile his work to see?",
           "Did he who made the lamb make thee?",
           "",
           "Tyger, tyger, burning bright",
           "In the forests of the night,",
           "What immortal hand or eye",
           "Dare frame thy fearful symmetry?"
         ],
           }
         }
       },
       annotations: {
         1: {
            id: 1,
            body: "This poem is about tigers",
            start_idx: 0,
            end_idx: 10
         }
       },
       comments: {
         1: {
           id: 1,
           annotation_id: 1,
           vote_score: 23,
           body: "I don't think it's that simple."
         }
       },
       ui: {
         loading: true/false
       },
       errors: {
         login: ["Incorrect username/password combination"],
         annotationForm: ["Annotation body cannot be blank"],
         commentForm: ["Comment body cannot be blank"]
       },
       session: {
         currentUser: {
           id: 57,
           username: "Yeats",
           img_url: "https://cdn.pixabay.com/poem_avatar.jpg"
         }
       }
     }
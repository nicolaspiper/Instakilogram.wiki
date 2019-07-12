```
{
    entities:
        {
            users:
                {
                    user_id:
                        {
                            username: username,
                            posts: [post_ids],
                            comments: [comment_ids],
                            post_likes: [post_like_ids],
                            comment_likes: [comment_like_ids]
                        },
                    4:
                        {
                            username: "thebestusername",
                            posts: [13, 17, 19],
                            comments: [8, 9, 15],
                            post_likes: [10, 13],
                            comment_likes: [9, 16]
                        },
                },
            posts:
                {
                    post_id:
                        {
                            photo_id/photo_reference: id/url,
                            user_id: id,
                            caption_body: text,
                            post_likes: [comment_like_ids],
                            comments: [comment_id1, comment_id2],
                            date: date_created_at
                        },
                    1:
                        {
                            photo_id/photo_reference: id/url,
                            user_id: 3,
                            caption_body: "Chillin' on the beach",
                            post_likes: [5, 7, 9],
                            comments: [3, 18],
                            date: 9/10/2010
                        }
                },
            comments:
                {
                    comment_id:
                        {
                            post_id: id,
                            parent_comment_id: id,
                            user_id: id,
                            comment_body: text,
                            comment_likes: [comment_like_ids]
                            date: date_created_at
                        }
                    3:
                        {
                            post_id: 1,
                            parent_comment_id: nil,
                            user_id: 5,
                            comment_body: "such a cool vacation spot, where is it?",
                            comment_likes: [3,4,7]
                            date: 10/10/2010
                        }
                },
            post_likes:
                {
                    post_like_id:
                        {
                            liker_id: id,
                            liked_id: id
                        }
                    5:
                        {
                            liker_id: 3,
                            liked_id: 7
                        }
                },
            comment_likes:
                {
                    comment_like_id:
                        {
                            liker_id: id,
                            liked_id: id
                        }
                    5:
                        {
                            liker_id: 3,
                            liked_id: 7
                        }
                },
            
        },
    session: 
        {
            current_user_id: 8
        },
    errors: 
        {
            session:
                {
                    errors: [error1, error2, error3]
                },
            posts: 
                {
                    errors: []
                },
            comments:
                {
                    errors: []
                },
            post_likes:
                {
                    errors: []
                },
            comment_likes:
                {
                    errors: []
                },
        }
}
```
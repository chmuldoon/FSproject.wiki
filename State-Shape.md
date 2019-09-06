```{
  users: {
    1: {
      id: 1,
      username: username,
      email: email,
      password_digest: password_digest,
      session_token: session_token,
      posts: [array of post ids]
    }
  }
  posts: {
    1: {
      id: 1,
      user_id: 1,
      location: location,
      photo_id: 1,
      likes: [array of user ids]
    }
  }
  likes: {
    1: {
      id: 1,
      post_id: 1,
      user_id: 1
    }
  }

  comments: {
    1: {
      id: 1,
      post_id: 1,
      author_id: 1,
      parent_id: 1,
      content: text,

    }
  }
}```
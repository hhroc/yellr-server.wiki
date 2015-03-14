###admin/approve_post.json###

All admin api's require a token to be passed in.  See [get_access_token.json](https://github.com/hhroc/yellr/wiki/API-Documentation#adminget_access_tokenjson) for more information.

    admin/approve_post.json?token=238236fa-0e1a-499c-8051-c46e2f416387

This end point is used to approve a post for viewing.  All posts start as 'not approved', thus no one can see them.  This method marks a post allowed for viewing.  This is a HTTP POST end point.

There is a single field:

    post_id
        This is the ID of the desired post to delete.

Example response:

    {
        "post_id": 5,
        "success": true
    }

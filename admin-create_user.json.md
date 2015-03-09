###admin/create_user.json###

All admin api's require a token to be passed in.  See [get_access_token.json](https://github.com/hhroc/yellr/wiki/API-Documentation#adminget_access_tokenjson) for more information.

    admin/create_user.json?token=238236fa-0e1a-499c-8051-c46e2f416387

This allows for creating new users.  This is a HTTP POST request.

The following fields are required:

    user_type
        This is the type of the user.  Valid values are: admin, moderator, subscriber, user

    user_name
        This is a username that is used to login with.

    password
        The password for the username.  There are no restrictions to this field.

    first_name
        First name of the user.

    last_name
        Last name of the user.

    email
        The email address of the user.

    organization_id
        The organization_id the user belongs to. 
        (see: https://github.com/hhroc/yellr-server/wiki/admin-get_organizations.json )

    fence_top_left_lat
        
        Users default top left geo fence box latitude value.

    fence_top_left_lng

        Users default top left geo fence box longitude value.

    fence_bottom_right_lat

        Users default bottom right geo fence box latitude value.

    fence_bottom_right_lng

        Users default bottom right geo fence box longitude value.

A response looks like:

    {
        "user_id": 3,
        "success": true
    }


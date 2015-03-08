###admin/get_assignment_responses.json###

All admin api's require a token to be passed in.  See [get_access_token.json](https://github.com/hhroc/yellr/wiki/API-Documentation#adminget_access_tokenjson) for more information.

    admin/get_assignment_responses.json?token=238236fa-0e1a-499c-8051-c46e2f416387&assignment_id=<assignment_id>&start=<start_post_index>&count=<post_count>

This is returns all of the posts associated with an assignment.  It is a HTTP GET request, and takes the following fields:

    assignment_id
        This is the id within the database of the assignment.

    [ OPTIONAL ]
    start
        This is the post index to start the response from.  This is useful for paging.

    [ OPTIONAL ]
    count
        This can be used to limit the number of posts that are returned.  This is useful for paging.

    [ OPTIONAL ]
    deleted
        This will return only the deleted posts if set to a non-zero int.  If omitted or set to 0, 
        posts that are not deleted will be returned.

Note: that the media_objects array will hold all of the media objects associated with the post.

This is what a valid response looks like:

    {
        "post_count": 2,
        "posts": [
            {
                "deleted": false,
                "verified_user": false,
                "post_id": 2,
                "client_id": "120ce16c-4d52-48e4-8f7a-11e8ee49879c",
                "language_code": "en",
                "lat": 43.1,
                "lng": -77.5,
                "post_datetime": "2015-01-07 15:19:26.948721",
                "media_objects": [
                    {
                        "media_id": "d4d8a1d7-92c4-425d-b722-a21b95537295",
                        "file_name": "4c1c23ab-d989-49fc-af1a-594a38cc1339.jpg",
                        "preview_file_name": "4c1c23ab-d989-49fc-af1a-594a38cc1339p.jpg",
                        "media_text": "Going out to Da CLUB!!!",
                        "caption": "",
                        "media_type_description": "Text.",
                        "media_type_name": "text"
                    }
                ],
                "user_id": 3,
                "title": "",
                "assignment_id": 1,
                "language_name": "English"
            },
            {
                "deleted": false,
                "verified_user": false,
                "post_id": 1,
                "client_id": "c844debc-7671-4226-aada-b8b4bf58040b",
                "language_code": "en",
                "lat": 43.1,
                "lng": -77.5,
                "post_datetime": "2015-01-07 15:19:26.665846",
                "media_objects": [
                    {
                        "media_id": "668ad40c-1c39-41b1-baf5-5cb9e3c5f64f",
                        "file_name": "4c1c23ab-d989-49fc-af1a-594a38cc1339.jpg",
                        "preview_file_name": "4c1c23ab-d989-49fc-af1a-594a38cc1339p.jpg",
                        "media_text": "Hopefully staying awake long enough to see the ball drop ... :/",
                        "caption": "",
                        "media_type_description": "Text.",
                        "media_type_name": "text"
                    }
                ],
                "user_id": 2,
                "title": "",
                "assignment_id": 1,
                "language_name": "English"
            }
        ],
        "success": true
    }

The file_name and preview_file_name fields are used in this manor:

    http://<root_domain>/media/<file_name>

    - and -

    http://<root_domain>/media/<preview_file_name>
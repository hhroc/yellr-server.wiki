###admin/get_my_collections.json###

All admin api's require a token to be passed in.  See [get_access_token.json](https://github.com/hhroc/yellr/wiki/API-Documentation#adminget_access_tokenjson) for more information.

    admin/get_my_collections.json?token=238236fa-0e1a-499c-8051-c46e2f416387

Here is what a valid response looks like:

Note that assignment_id and assignment_name will be populated if the collection is associated with an assignment.  Each time an assignment is created, a collection is automatically created with it, and assigned to the assignment.

    {
        "collections": [
            {
                "name": "My First Collection",
                "tags": "first, yellr, posts, awesome",
                "enabled": true,
                "collection_datetime": "2014-09-04 22:44:01.727454",
                "decription": "A collection that I will put posts in.",
                "post_count": 43,
                "collection_id": 1,
                "assignment_id": null,
                "assignment_name": null,
            }
        ],
        "success": true
    }

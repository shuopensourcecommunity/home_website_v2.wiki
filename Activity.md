#### Request
`GET /activities/`


#### Response

**Title**|**Type**| **Description**
----|----|----|----|
title|string| title for activity
content|string| the main content of one activity
create_time|string| time of creation this activity
imgs|json|list of imgs url
start_time|string|start time of activity
end_time|string|end time of activity
location|string|where to hold
link|string|detail page of this activity

**Example**
```
{
    {
        title: "",
        content: "",
        create_time: "",
        imgs: {
            "",
            ""
        },
        start_time: "",
        end_time: "",
        location: "",
        link: ""
    },
    {
        ...
    },
    {
        ...
    },
}
```
Common API

[Getting the list of all Information Pages](https://github.com/Myrtilus/Docs/wiki/Common-API#getting-the-list-of-all-information-pages-western)

[Getting a particular Information Page](https://github.com/Myrtilus/Docs/wiki/Common-API#getting-a-particular-information-page-western)

[Getting the list of all Types](https://github.com/Myrtilus/Docs/wiki/Common-API#getting-the-list-of-all-types-western)

[Forgot Password](https://github.com/Myrtilus/Docs/wiki/Common-API#forgot-password-western)

***

### Getting the list of all Information Pages

**API Endpoint**
`/application/pages`

**Request Method**
`GET`

**Parameters**
`No Parameters required`

**Example Response**

`{
success: true,
informations: [
{
id: "2",
title: "About us",
content: "<p>edd dskjcn<strong> dcsocm<\/strong><\/p>\ \ ",
icon : "url"
},
]
}
`


***

Retrieving the list of information pages

\

**API Endpoint**

**/application/pages**

\

**Request Method**

**GET**

\

**Parameters**

No Parameters required.

\

**Example Response**

\

{

success: true,

informations: [

{

id: "2",

title: "About us",

content: "\<p\>edd dskjcn\<strong\> dcsocm\<\\/strong\>\<\\/p\>\\ \\ ",

icon : "url"

},

]

}

\

### Getting a particular Information Page {.western}

\

Retrieving the a particular information page

\

**API Endpoint**

**/application/page/{id}******

\

**Request Method**

**GET**

\

**Parameters**

No Parameters required.

\

**Example Response**

\

{

success: true,

title: "About us",

content: "\<p\>edd dskjcn\<strong\> dcsocm\<\\/strong\>\<\\/p\>\\ \\ ",

icon : "url"

}

\

\

### Getting the list of all Types {.western}

\

Retrieving the list of all service types.

\

**API Endpoint**

**/application/types**

\

**Request Method**

**GET**

\

**Parameters**

No Parameters required.

\

**Example Response**

\

{

"success": true,

"types": [

{

"id": "1",

"name": "Benz",

"icon":
"https:\\/\\/wag-prabakaran.s3.amazonaws.com\\/14158620471615367883",

"is\_default": "1",

"price\_per\_unit\_time": "50.00",

"price\_per\_unit\_distance": "50.00",

"base\_price": "500.00"

}

]

}

\

\

\

\

### Forgot Password {.western}

This endpoint is used to reset both user’s and provider’s password.

\

**API Endpoint**

**/application/forgot-password**

\

**Request Method**

**POST**

\

**Parameters**

\

  -------------- ---------------- ------------ ------------------
  **Required**   **Parameters**   **Format**   **Explanation**

  **X**          **type**         **int**      **1 =\> Walker**
                                               
                                               **2 =\> User**

  **X**          **email**        **string**   \
                                               
  -------------- ---------------- ------------ ------------------

\

**Example Response**

\

{

"success":true,

}

56

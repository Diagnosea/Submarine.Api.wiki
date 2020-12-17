
In the future of Diagnosea and Submarine, licensing will be a core part of the process in order to support pricing schemes that will earn some form of return on the product. These licenses need to be easily updatable by a user but also access controlled by some form of "licenser" permission gap -- we don't want standard users to be able to update their records and gain access to features. While how that happens is to be decided in the future, the following documentation will cover the initial data structure for licenses.

```
{
    "id": "18075035-59f1-4e83-b696-d0a7b804e378",
    "key": "aoOIDOAJosanfoIASJoasASJoqwwendaAOJnadoaj",
    "created": "2020-12-17T17:47:53.807Z",
    "userId": "fb85398c-eec4-4529-a063-e4db47f6e2fd",
    "products": [
        {
            "name": "Submarine",
            "created": "2020-12-17T17:47:53.807Z",
            "expiration": "2021-12-17T17:47:53.807Z"
        }
    ]
}
```

Above is the data structure for a license.

- The license key is a BCrypt hash only associated with the authorising audience. If we wanted to get the license and we only had an authorisation payload (e.g. a JWT payload), we can use the `Audience` claim to retrieve the license under that user. 
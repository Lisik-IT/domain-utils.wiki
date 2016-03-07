
## Name
`Name` ValueObject consists of `FirstName` and `LastName` Value Objects. getValue method returns combined first and last name.

### Hibernate info

Due to hibernate limitations you need to explicitly declare column names in you entity. Example:

```
    @Columns(columns = {
            @Column(name = "contact_first_name"),
            @Column(name = "contact_last_name")
    })
    private Name contact;
``` 
Models
------
In MVC frameworks models are responsible of the database interaction logic. Go-Web take advantage of [GORM](https://gorm.io/) library to provide them (see [GORM documentation](https://gorm.io/docs/models.html) for more information about models).

To create a new model you can use its specific CLI command:

`./alfred model:create <model_name>`

Models are located in: *<go-web>/database/model*

.. warning::
    After manually creating a model, developers may need to register it: to do so, the controller needs to be added to Models list defined in *register/register.go*

Migration
---------
Migrations are like version control for your database, allowing your team to easily modify and share the application’s database schema.
Developers can creates new migration as follows:

`./alfred migration:up`

Developer can find its newly created migration files in <go-web>/database/migration directory.

Seeding
-------
By implementing "Seed" method you'te able to seed your table with a "fake" data.
Go-Web uses *[GoFakeIt](https://github.com/brianvoe/gofakeit)* as faker library.

See the below example:

```
// Execute model seeding
func (User) Seed(db *gorm.DB) {
    for i := 0; i < 10; i++ {
        password := gofakeit.Password(true, true, true, true, false, 32)
	encryptedPassword, _ := bcrypt.GenerateFromPassword([]byte(password), 14)

	user := User{
	    Name:     gofakeit.FirstName(),
	    Surname:  gofakeit.LastName(),
            Username: gofakeit.Username(),
	    Password: string(encryptedPassword),
        }

	if err := db.Create(&user).Error; err != nil {
		exception.ProcessError(err)
	}
    }
}
```

Seeder may be executed by running the following command:

`./alfred database:seed <model_name>`

This executes the specified model seeder. Omitting the model name the command will run every model seeder's.


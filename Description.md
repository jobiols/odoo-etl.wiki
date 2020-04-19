ETL is an Odoo module developed to move data between databases easily. It
can be used for data migration from different Odoo versions **Not necessarily
consecutive**, data synchronization between Odoo databases, joining of Odoo
databases, and also cleaning data from Odoo databases.

**A warning about migrations**: Do not think that Odoo ETL has the magic "Migrate Button" which can solve all the issues, within the migration process between major versions. It is indeed a complicated process which needs a more than a basic understanding of odoo models.

ETL is an abbreviation for extraction, transformation and loading.
The module usually runs in a separate database but can also be installed in
the target database.

ETL project was cloned from ingadhoc/odoo-ETL and was migrated from Odoo V8/9 to V12 so it has not been tested in prior versions.

There are advantages of using the ETL module like the following:

- Can be used by functional consultants.
- Simple development, native Odoo methods.
- is an Odoo module.
- Works in most Odoo version 12.
- Multiple uses as mentioned earlier.
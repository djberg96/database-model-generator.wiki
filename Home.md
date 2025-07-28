## Description
The database-model-generator library is a Ruby library for generating an ActiveRecord model from an existing database table. This will install a "dmg" executable that you can use from the command line.

This is aimed at Rails users who are not developing green field applications, but instead are constrained by an existing database they must model.

## History
This gem was originally called "oracle-model-generator" because that was the only vendor it supported. However, I have since added SQLServer support and plan to add PostgreSQL support.

## Synopsis

Using the command line tool:

`dmg -T oracle -d your_database -t locations -u some_user -p some_password`

The above command results in a file called "location.rb". This is an
ActiveRecord model declaration, with all validations, primary keys,
table name and belongs_to relationships defined.

If your LOCATIONS table looks like this:

```sql
  create table locations(
    location_id number(4,0) primary key,
    street_address varchar2(40), 
    postal_code varchar2(12),
    city varchar2(30) not null
    state_province varchar2(25),
    country_id CHAR(2),
    constraint "LOC_C_ID_FK" FOREIGN KEY (country_id)
      references COUNTRIES (country_id)
  )
```

The omg library will generate this:

```ruby
  class Location < ActiveRecord::Base
    set_table_name :locations
    set_primary_key :location_id

    # Table relationships

    belongs_to :countries

    # Validations
    
    validates :location_id, :presence => true, :numericality => {
      :less_than_or_equal_to => 9999, 
      :greater_than_or_equal_to => -9999,
      :only_integer => true
    }

    validates :street_address, :length => {:maximum => 40}
    validates :postal_code, :length => {:maximum => 12}
    validates :city, :length => {:maximum => 30}, :presence => true
    validates :state_province, :length => {:maximum => 25}
    validates :country_id, :length => {:maximum => 2}
  end
```

It will also generate a corresponding test file, normally rspec, but here's a test-unit version.

For the above example you will see some tests like this:

```ruby
class TC_Location < Test::Unit::TestCase
  def setup
    @location = Location.new
  end

  test 'table name is locations' do
    assert_equal('locations', Location.table_name)
  end

  test 'primary key is location_id' do
    assert_equal('location_id', Location.primary_key)
  end

  test 'location_id basic functionality' do
    assert_respond_to(@location, :location_id)
    assert_nothing_raised{ @location.location_id }
    assert_kind_of(Numeric, @location.location_id)
  end

  test 'location_id must be a number' do
    @location.location_id = 'test_string'
    assert_false(@location.valid?)
    assert_true(@location.errors[:location_id].include?('is not a number'))
  end

  test 'location_id cannot exceed the value 9999' do
    @location.location_id = 10000
    assert_false(@location.valid?)
    assert_true(@location.errors[:location_id].include?('must be less than or equal to 9999'))
  end

  # ... and so on.
end
```

## Options
Available options for the Database Model Generator are:
```
  -h, --help     => Display the help text you're looking at now.
  -t, --table    => The name of the table you wish to model.
  -v, --view     => The name of the view you wish to model.
  -o, --output   => The name of the file to create.
  -u, --user     => The username used to establish a connection to the database.
  -p, --password => The password used to establish a connection to the database.
  -d, --database => The name of the database to connect to.
  -s, --server   => The database server hostname (for SQL Server).
  -P, --port     => The database server port (default: 1433 for SQL Server).
  -T, --type     => Database type: 'oracle' or 'sqlserver' (auto-detected if not specified).
  -r, --rails    => The version of rails you're using (2 or higher).
  -x, --tests    => Generate tests using testunit, minitest or rspec.
  -c, --class    => Class name for the generated table (optional)
```

  Database Connection Examples:

    # Oracle (traditional):
    dmg -T oracle -d localhost:1521/XE -u scott -p tiger -t users

    # SQL Server:
    dmg -T sqlserver -s localhost -P 1433 -d mydb -u sa -p password -t users

    # Auto-detection (Oracle if no server specified, SQL Server if server specified):
    dmg -d localhost:1521/XE -u scott -p tiger -t users        # Oracle
    dmg -s localhost -d mydb -u sa -p password -t users        # SQL Server

If no user or password are supplied, then the generator will attempt to glean that information using a combination of the database name and your .dbrc file. If that cannot be found, then an error is raised.

If no output file is supplied then the file generated will match the name of the table, minus the 's' if present, with a .rb extension. This is lazy, but it is orders of magnitude easier for you to rename a file than it is for me to deal with all possible permutations. Note that the output file name is also used as the basis for the class name.

If no tests option is specified then a spec file (rspec 3), will be generated that includes some basic tests to backup the builtin validations. Legal options are 'testunit', 'minitest', 'rspec', or 'none'. If you specify 'none', then no test file is generated.

Note that this used to default to test-unit, but currently now defaults to rspec.

## Examples:

```bash
    # Create a User model for the users table (current rails)
    dmg -d some_database -u scott -p tiger -t users

    # Create a User model for the users table (rails 2)
    dmg -d some_database -r 2 -u scott -p tiger -t users

    # Same thing, using dbi-dbrc behind the scenes
    dmg -d some_database -t users

    # Create a Lily model for the lilies table, and specify the output file.
    dmg -d some_database -u scott -p tiger -t lilies -o lily.rb
```
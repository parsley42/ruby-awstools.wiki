AWSTools is heavily designed around API templates. Many AWS API calls take
complex data structures consisting of hashes and arrays. Instead of doing
a lot of hand-coding of the contents of these data structures, we load the
data structures from YAML file templates.

## Template loading algorithm
Scripts and tools call <mgr>.load_template(facility, file)

- Template loading always looks for library default, then search path, then subdirectories of project repository; throws error if no template found
- Template structure is always a hash at first two levels
- During load, second-level hashes of successive loads override earlier loads; e.g. items defined under "metadata" replace previously defined items, but "metadata" from the project repository doesn't completely replace "metadata" found in the search path
- The library will generally load generic templates first (e.g. templates that apply to _every_ instance of creating an ec2 instance), followed by loading a specific instance; e.g. a MariaDB RDS definition, or an apache_public instance definition

TBD: name convention for generic file. Probably: ec2.yaml, route53.yaml, etc.
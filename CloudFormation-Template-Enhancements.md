TODO: clean up and update content transplanted from README.md

### Context Specific Expansion

Individual tools like `cfn` will perform context specific expansion of
certain elements of the form $$var, and these will documented with the
individual tool
* $$Network - Context-specific expansion; individual tools interpret
  these in a service-specific fashion (e.g. see `cfn`, below)

# cfn - CloudFormation template generator and management

## Background
`cfn` started from the simple idea that writing CloudFormation templates
in YAML and trivially converting them to JSON was more convenient than
hand-writing JSON. Ruby can do this trivially, but that led to another idea:
as long as we're loading YAML into a data structure, why not perform some
(relatively) simple processing, to:
- Centralize configuration into a single file (as much as possible)
- Reduce the amount of hand-editing of templates
- Use automatic generation of things like Outputs, Parameters and tags to
make templates more robust and less error-prone

At the same time, using the aws ruby sdk, we can also handle validating,
creating, updating and deleting stacks, taking care of S3 URLs and vastly
simplifying the process of creating modular stacks.

## Description
`cfn` is the tool for generating CloudFormation(CF) templates and
creating/updating CF stacks. It is designed around a project directory
structure that consists of a `cloudconfig.yaml` with site-specific
configuration such as lists of users, subnets, CIDRs, S3 bucket name
and prefix, etc. Sub-directories contain yaml-formatted templates
that are read and processed by the `cfn` tool to generate more complicated
sets of CF JSON templates, by expanding and modifying the yaml
templates based on data in `cloudconfig.yaml`. For example, you can
provide a list of CIDRs used by your organization, and when the template
processor sees `Ref: $OrgCIDRs`, it will do a smart expansion based
on the type of resource being processed.

`ruby-awstools` comes with a `sample/` project directory that you can copy
to your own project. The intention is that a project will encapsulate
your AWS CF stacks and configuration, and be managed in an internal
repository, similar to what might be done with with `puppet` or `ansible`.

## Features
* Simpler Tags specification; { foo: bar } vs. { Key: foo, Value: bar } (can
be mixed)
* Variable expansion to get values from global config, cloudformation outputs,
etc.
* $$CidrList will perform intelligent expansion of lists of CIDRs
provided in cloudconfig.yaml; see **Resource Processing**

## Conventions
To enable intelligent processing and automatic generation, `cfn` uses certain
naming conventions in template files:
* Stack resources all have names like **<Something>Stack**, e.g.
  **SecurityGroupsStack**
* Names of Outputs are the same as the name of the resource they reference,
  except in special cases where a single resource generates multiple related
  outputs
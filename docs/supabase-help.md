# Supabase CLI Complete Documentation

## NAME
supabase - Supabase CLI for managing Supabase projects

## SYNOPSIS
**supabase** [*OPTIONS*] *COMMAND* [*ARGS*...]

## DESCRIPTION
The Supabase CLI is a command-line tool for managing Supabase projects, databases, functions, and deployments. It provides a comprehensive interface for local development, project management, and cloud operations.

Supabase is an open-source Firebase alternative that provides a Postgres database, authentication, instant APIs, edge functions, realtime subscriptions, and storage.

## GLOBAL OPTIONS
- `--create-ticket` - Create a support ticket for any CLI error
- `--debug` - Output debug logs to stderr  
- `--dns-resolver [native|https]` - Lookup domain names using the specified resolver (default: native)
- `--experimental` - Enable experimental features
- `-h, --help` - Show help information
- `--network-id STRING` - Use the specified docker network instead of a generated one
- `-o, --output [env|pretty|json|toml|yaml]` - Output format of status variables (default: pretty)
- `--profile STRING` - Use a specific profile for connecting to Supabase API (default: "supabase")
- `-v, --version` - Show version information
- `--workdir STRING` - Path to a Supabase project directory
- `--yes` - Answer yes to all prompts

## COMMANDS

### Project Management

#### init
Initialize a local project

**Usage:** `supabase init [flags]`

**Flags:**
- `--force` - Overwrite existing supabase/config.toml
- `-h, --help` - Help for init
- `-i, --interactive` - Enables interactive mode to configure IDE settings
- `--use-orioledb` - Use OrioleDB storage engine for Postgres

#### start
Start the local Supabase stack

**Usage:** `supabase start [flags]`

#### stop  
Stop the local Supabase stack

**Usage:** `supabase stop [flags]`

#### status
Show status of the local Supabase stack

**Usage:** `supabase status [flags]`

#### link
Link to a remote Supabase project

**Usage:** `supabase link [flags]`

#### unlink
Unlink from a remote Supabase project

**Usage:** `supabase unlink [flags]`

### Authentication

#### login
Authenticate with Supabase

**Usage:** `supabase login [flags]`

#### logout
Log out of Supabase

**Usage:** `supabase logout [flags]`

### Database Management

#### db
Manage the local Postgres database

**Usage:** `supabase db [command]`

**Available Commands:**
- `branch` - Manage database branches
- `diff` - Show schema differences
- `dump` - Dump database schema and data
- `lint` - Lint database schema
- `push` - Push local schema changes to remote
- `remote` - Manage remote database
- `reset` - Reset local database
- `start` - Start local database
- `stop` - Stop local database

#### migration
Manage database migrations

**Usage:** `supabase migration [command]`

**Available Commands:**
- `list` - List all migrations
- `new` - Create a new migration
- `repair` - Repair migration history
- `squash` - Squash migrations into a single file
- `up` - Apply pending migrations

#### gen
Run code generation tools

**Usage:** `supabase gen [command]`

**Available Commands:**
- `bearer-jwt` - Generate a Bearer Auth JWT for accessing Data API
- `signing-key` - Generate a JWT signing key  
- `types` - Generate types from Postgres schema

#### postgres-config
Manage Postgres database configuration

**Usage:** `supabase postgres-config [command]`

#### snippets
Manage Supabase SQL snippets

**Usage:** `supabase snippets [command]`

### Functions and APIs

#### functions
Manage Supabase Edge functions

**Usage:** `supabase functions [command]`

**Available Commands:**
- `delete` - Delete a function
- `deploy` - Deploy a function
- `download` - Download a function
- `list` - List all functions
- `new` - Create a new function
- `serve` - Serve functions locally

### Storage

#### storage
Manage Supabase Storage objects

**Usage:** `supabase storage [command]`

### Authentication and Security

#### secrets
Manage Supabase secrets

**Usage:** `supabase secrets [command]`

**Available Commands:**
- `list` - List all secrets
- `set` - Set a secret value
- `unset` - Unset a secret

#### sso
Manage Single Sign-On (SSO) authentication for projects

**Usage:** `supabase sso [command]`

#### ssl-enforcement
Manage SSL enforcement configuration

**Usage:** `supabase ssl-enforcement [command]`

#### encryption
Manage encryption keys of Supabase projects

**Usage:** `supabase encryption [command]`

### Network and Domains

#### domains
Manage custom domain names for Supabase projects

**Usage:** `supabase domains [command]`

#### vanity-subdomains
Manage vanity subdomains for Supabase projects

**Usage:** `supabase vanity-subdomains [command]`

#### network-bans
Manage network bans

**Usage:** `supabase network-bans [command]`

#### network-restrictions
Manage network restrictions

**Usage:** `supabase network-restrictions [command]`

### Organization Management

#### orgs
Manage Supabase organizations

**Usage:** `supabase orgs [command]`

#### projects
Manage Supabase projects

**Usage:** `supabase projects [command]`

**Available Commands:**
- `create` - Create a new project
- `delete` - Delete a project
- `list` - List all projects

#### config
Manage Supabase project configurations

**Usage:** `supabase config [command]`

### Backup and Branching

#### backups
Manage Supabase physical backups

**Usage:** `supabase backups [command]`

#### branches
Manage Supabase preview branches

**Usage:** `supabase branches [command]`

### Development and Testing

#### bootstrap
Bootstrap a Supabase project from a starter template

**Usage:** `supabase bootstrap [template] [flags]`

**Flags:**
- `-h, --help` - Help for bootstrap
- `-p, --password STRING` - Password to your remote Postgres database

#### test
Run tests

**Usage:** `supabase test [flags]`

#### seed
Seed your local database

**Usage:** `supabase seed [flags]`

#### services
Manage Supabase services

**Usage:** `supabase services [command]`

#### inspect
Inspect your Supabase project

**Usage:** `supabase inspect [command]`

### Additional Commands

#### completion
Generate autocompletion script for the specified shell

**Usage:** `supabase completion [bash|zsh|fish|powershell]`

#### help
Show help about any command

**Usage:** `supabase help [command]`

## EXAMPLES

### Project Setup
```bash
# Initialize a new project
supabase init

# Start local development environment
supabase start

# Link to remote project
supabase link --project-ref your-project-ref
```

### Database Operations
```bash
# Create a new migration
supabase migration new create_users_table

# Apply migrations
supabase migration up

# Generate TypeScript types
supabase gen types typescript --local

# Reset local database
supabase db reset
```

### Function Management
```bash
# Create a new function
supabase functions new my-function

# Deploy a function
supabase functions deploy my-function

# Serve functions locally
supabase functions serve
```

### Project Management
```bash
# List all projects
supabase projects list

# Create a new project
supabase projects create my-project

# Show project status
supabase status
```

## FILES
- `~/.supabase/` - User configuration directory
- `./supabase/` - Project configuration directory
- `./supabase/config.toml` - Project configuration file
- `./supabase/migrations/` - Database migration files
- `./supabase/functions/` - Edge function source code
- `./supabase/seed.sql` - Database seed file

## ENVIRONMENT VARIABLES
- `SUPABASE_ACCESS_TOKEN` - Access token for Supabase API authentication
- `SUPABASE_DB_PASSWORD` - Password for local database connection
- `SUPABASE_INTERNAL_HOST` - Internal host for local development
- `SUPABASE_ACTIVE_HELP` - Enable or disable active help in completions

## EXIT STATUS
- **0** - Success
- **1** - General error
- **2** - Command line usage error

## SEE ALSO
docker(1), psql(1), curl(1)

Online documentation: https://supabase.com/docs/guides/cli

## AUTHOR
Supabase CLI is developed by Supabase Inc.

This documentation was created by Lenik <supabase-enh@bodz.net> for the supabase-enh package.

## COPYRIGHT
Copyright (C) 2026 Lenik <supabase-enh@bodz.net>

This is free software; see the source for copying conditions. There is NO warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

This program is licensed under the GNU General Public License version 3 or later.

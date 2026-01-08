# SailPoint SSD Project - IdentityIQ 8.3

This is a SailPoint Services Standard Deployment (SSD) v7.0.2 project for IdentityIQ 8.3.

## Project Information

- **IdentityIQ Version**: 8.3
- **SSD Version**: 7.0.2 GA
- **Database**: MySQL
- **Application Server**: Apache Tomcat 9.0
- **Java Version**: JDK 17

## Prerequisites

- Apache Ant 1.10.15+ (installed to: `C:\apache-ant-1.10.15`)
- JDK 17 (installed to: `C:\Program Files\Java\jdk-17`)
- Apache Tomcat 9.0
- MySQL Database
- Git

## Environment Setup

### 1. Environment Variables Required

Set these system environment variables:

```
JAVA_HOME=C:\Program Files\Java\jdk-17
ANT_HOME=C:\apache-ant-1.10.15
PATH=%PATH%;%ANT_HOME%\bin;%JAVA_HOME%\bin
```

### 2. Configuration Files

**IMPORTANT**: The following files contain sensitive information and are excluded from Git:

- `build.properties` - Main build configuration
- `servers.properties` - Server hostname mappings
- `*.target.properties` - Environment-specific tokens
- `*.iiq.properties` - IIQ-specific properties

**First-time setup:**

1. Copy `build.properties.template` to `build.properties`
2. Copy `servers.properties.template` to `servers.properties`
3. Update with your environment-specific values
4. **NEVER commit the actual files with passwords to Git**

### 3. Build Properties Configuration

Edit `build.properties` and update these critical settings:

```properties
# Your environment
IIQHome=C:/Program Files/Apache Software Foundation/Tomcat 9.0/webapps/identityiq
customer=YourCompanyName

# Database (update credentials!)
db.url=jdbc:mysql://localhost:3306/identityiq?...
db.userid=YOUR_DB_USERNAME
db.password=YOUR_DB_PASSWORD

# Tomcat Manager (for deployment)
manager.login=YOUR_TOMCAT_MANAGER_USERNAME
manager.pw=YOUR_TOMCAT_MANAGER_PASSWORD
```

### 4. Server Properties Configuration

Edit `servers.properties` and update your hostname:

```properties
ARPC=sandbox
```

Replace `ARPC` with your actual computer name (from `echo %COMPUTERNAME%`).

## Build Commands

### Common Ant Targets

```cmd
# List all available targets
ant -p

# Clean build artifacts
ant clean

# Build the project
ant build

# Create WAR file
ant war

# Import configuration to running IIQ
ant import

# Import with auto-refresh (for development)
ant importdynamic

# Full clean build and WAR creation
ant clean build war
```

### Database Commands

```cmd
# Create database schema
ant create-db

# Drop database (WARNING: destructive!)
ant drop-db

# Upgrade database schema
ant upgrade-db
```

### Deployment Commands

```cmd
# Deploy WAR to Tomcat (requires manager credentials)
ant deploy

# Undeploy from Tomcat
ant undeploy

# Reload application
ant reload
```

## Project Structure

```
├── base/              # Base IIQ configuration
├── config/            # Custom IIQ objects (Rules, Workflows, etc.)
│   ├── Application/
│   ├── Rule/
│   ├── Workflow/
│   └── ...
├── src/               # Custom Java source code
├── web/               # Web resources (CSS, JSP, etc.)
├── scripts/           # Ant build scripts
├── doc/               # Documentation
├── lib/               # Build libraries
├── build/             # Build output (generated, not in Git)
└── dist/              # Distribution files (generated, not in Git)
```

## Development Workflow

### Making Changes

1. Create a feature branch:
   ```cmd
   git checkout -b feature/your-feature-name
   ```

2. Make your changes in appropriate directories:
   - XML objects → `config/`
   - Java code → `src/`
   - Web resources → `web/`

3. Build and test:
   ```cmd
   ant clean build
   ```

4. For config-only changes:
   ```cmd
   ant importdynamic
   ```

5. For Java changes (requires WAR rebuild):
   ```cmd
   ant war
   # Then deploy the WAR to Tomcat
   ```

6. Commit changes:
   ```cmd
   git add <files>
   git commit -m "Description of changes"
   ```

7. Merge to main:
   ```cmd
   git checkout main
   git merge feature/your-feature-name
   ```

### Best Practices

- **Security**: Never commit passwords or sensitive data
- **Testing**: Always test in sandbox before deploying to prod
- **Documentation**: Comment complex rules and workflows
- **Naming**: Use consistent naming conventions
- **Tokens**: Use `%%TOKEN%%` syntax for environment-specific values
- **Backup**: Always backup database before major deployments

## Enabled Tools

This SSD deployment includes:

- ✅ Generic Importer
- ✅ Report Extractor
- ✅ Correlation Migrator
- ✅ Workgroup Migrator
- ✅ Certification Closer
- ✅ Mock Integration Executor
- ✅ SSP Performance Tools
- ✅ Plugin Importer

## Troubleshooting

### "Ant not recognized"
- Verify `ANT_HOME` environment variable is set
- Verify `%ANT_HOME%\bin` is in PATH
- Restart terminal/IDE after setting variables

### "JAVA_HOME not set"
- Verify `JAVA_HOME` points to JDK (not JRE)
- Use: `C:\Program Files\Java\jdk-17`

### "Build failed - unable to locate tools.jar"
- Ensure using JDK, not JRE
- Verify `jdk.home.1.6` in build.properties

### "Database connection failed"
- Verify MySQL is running
- Check `db.url`, `db.userid`, `db.password` in build.properties
- Test connection manually

### "Import failed"
- Ensure IdentityIQ is running
- Verify `console_user` credentials
- Check IIQ application URL and port

## Documentation

Detailed documentation is available in the `doc/` directory:

- `Services-Standard-Build-User-Guide.pdf` - Complete SSD guide
- `SSD_Deployer_UserGuide.pdf` - Deployment guide
- `SSF_FeaturesAndFrameworks_UserGuide.pdf` - SSF features
- Tool-specific guides in `doc/`

## Support

For SailPoint documentation and support:
- SailPoint Compass: https://community.sailpoint.com/
- IdentityIQ Documentation
- SSD Documentation in `doc/` folder

## Version History

- **2026-01-07**: Initial SSD setup with v7.0.2 GA
  - IdentityIQ 8.3
  - JDK 17
  - Apache Ant 1.10.15
  - Tomcat 9.0
  - MySQL database

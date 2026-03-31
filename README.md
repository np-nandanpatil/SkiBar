The existing README is extremely minimal and doesn't accurately reflect the actual codebase. Here's a new complete README.md:

# SkiBar

SkiBar is a comprehensive skill and knowledge exchange platform built with Java Swing. It connects learners and teachers by facilitating knowledge sharing, study partnerships, and educational resource distribution within an intuitive desktop application.

## Features

- **User Registration System**: Collect user information including class level, subjects they want to learn, and subjects they're proficient in
- **Knowledge Sharing Marketplace**: Match users who want to teach with those who want to learn specific subjects
- **Study Partner Matching**: Connect students with compatible learning interests
- **File Upload System**: Allow users to share educational materials and PDFs
- **Study Materials Repository**: Browse and access shared educational resources
- **Interactive GUI**: Clean, user-friendly interface with consistent navigation and branding

## Tech Stack

- **Language**: Java
- **GUI Framework**: Java Swing
- **Database**: SQL (JDBC connectivity)
- **Build System**: Standard Java compilation
- **Resources**: Image assets (logo, QR codes)

## Project Structure

```
SkiBar/
├── src/
│   ├── SkiBarApp.java           # Main application entry point
│   ├── userinfo.java            # User registration form
│   ├── KnowledgeSharingDialog.java  # Knowledge sharing prompt
│   ├── LearningInterestPage.java    # Display interested learners
│   ├── StudyPartnersPage.java       # Study partner matching
│   ├── FileUploadPage.java          # PDF upload functionality
│   ├── StudyMaterialsPage.java      # Materials browser
│   ├── ThankYouDialog.java          # Confirmation dialogs
│   ├── SorryPage.java              # Error/unavailable content
│   └── resources/
│       ├── logo.jpg                # Application logo
│       └── qrcode.png             # QR code asset
├── out/production/SkiBar/          # Compiled classes
└── README.md
```

## Installation

### Prerequisites
- Java Development Kit (JDK) 8 or higher
- SQL database (for user data storage)
- JDBC driver for your database

### Setup
1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd SkiBar
   ```

2. Ensure the `resources` folder contains the required assets:
   - `logo.jpg` - Application logo
   - `qrcode.png` - QR code image

3. Compile the Java files:
   ```bash
   javac -d out/production/SkiBar src/*.java
   ```

4. Configure database connection in the source files (update JDBC URLs and credentials as needed)

## Usage

### Running the Application
```bash
java -cp out/production/SkiBar SkiBarApp
```

### Application Flow
1. **Start**: Launch the main SkiBar application
2. **Registration**: Fill out user information form (class, learning interests, expertise areas)
3. **Knowledge Sharing**: Choose whether to share knowledge or just learn
4. **Matching**: View potential study partners and learners interested in your expertise
5. **Resource Sharing**: Upload educational materials or browse existing resources

### Key Components

- **Main Dashboard** (`SkiBarApp`): Central hub with navigation and user options
- **User Profile** (`userinfo`): Initial setup for user preferences and expertise
- **Knowledge Exchange** (`KnowledgeSharingDialog`): Facilitate teaching/learning connections
- **Study Groups** (`StudyPartnersPage`): Connect compatible study partners
- **Resource Library** (`StudyMaterialsPage`, `FileUploadPage`): Share and access educational materials

## Database Integration

The application uses JDBC for database connectivity to store:
- User profiles and preferences
- Subject expertise and learning interests
- Study material metadata
- Partnership connections

## Development Notes

- Consistent UI theme with light blue navigation bars (#C4F5FF)
- Arial font family used throughout the application
- Modular design with separate pages for different functionalities
- Event-driven architecture using Swing ActionListeners
- Image scaling and resource management for UI assets

## Contributing

1. Follow Java naming conventions
2. Maintain consistent UI styling
3. Test database connections before committing
4. Ensure all resource files are included in commits
# Architecture

This document provides an overview of the UNREAL-GUI architecture, including its folder structure, design patterns, and key components.

## Overview

UNREAL-GUI follows the **Model-View-ViewModel (MVVM)** architectural pattern, which separates the application into three main components:

1. **Model**: Represents the data and business logic
2. **View**: Represents the UI elements and their layout
3. **ViewModel**: Acts as a bridge between the Model and View, handling data binding and commands

## Technology Stack

- **Framework**: .NET 10
- **UI Framework**: iNKORE.UI.WPF.Modern (WinUI-inspired WPF framework)
- **MVVM Framework**: CommunityToolkit.Mvvm

## Folder Structure

The project is organized into a clear folder structure that reflects the MVVM pattern:

```
unreal-GUI/
├── App/                     # Application resources and utilities
├── Converters/              # Value converters for data binding
├── Icon/                    # Application icons
├── Image/                   # Image resources
├── Model/                   # Data models and business logic
│   ├── Archive/             # Archive-related models
│   ├── Basic/               # Core utility models
│   └── Features/            # Feature-specific models
├── View/                    # UI views (XAML files)
│   └── DialogContent/       # Content for dialog windows
├── ViewModel/               # View models
├── App.xaml                 # Application configuration
├── App.xaml.cs              # Application entry point
├── MainWindow.xaml          # Main window layout
├── MainWindow.xaml.cs       # Main window code-behind
└── unreal-GUI.csproj        # Project file
```

### Detailed Folder Descriptions

#### App/
Contains application-level resources, including command definitions and external executables.

- `Command.txt`: Command definitions and documentation
- `renom.exe`: External utility for file renaming

#### Converters/
Contains value converters used for data binding in XAML. These converters transform data between different types for display purposes.

- `BoolToInverseBoolConverter`: Converts a boolean value to its inverse
- `EqualityConverter`: Compares two values for equality
- `ImageCoordinateConverter`: Converts image coordinates between original and display dimensions
- `NullToVisibilityConverter`: Converts null values to visibility states
- `NullToVisibilityInverterConverter`: Inverse of NullToVisibilityConverter
- `StringToVisibilityConverter`: Converts string values to visibility states


#### Image/
Contains image resources used in the application.

- `Blank_2x.png`: Placeholder image

#### Model/
Contains the data models and business logic of the application, organized into subdirectories:

##### Archive/
- `PageTransitionAnimation.cs`: Handles page transition animations

##### Basic/
Core utility models:
- `CategoriesParser.cs`: Parses category information
- `CompressCore.cs`: Compression functionality
- `IniConfig.cs`: INI configuration handling
- `JsonConfig.cs`: JSON configuration handling
- `ModernDialog.cs`: Modern dialog implementation
- `OpusOggWaveReader.cs`: Audio file reader
- `SoundFX.cs`: Sound effects management
- `UpdateAndExtract.cs`: Update and extraction functionality
- `WindowsNotification.cs`: Windows notification handling

##### Features/
Feature-specific models:
- `AutoStart.cs`: Auto-start functionality
- `ClearCore.cs`: Cleaning functionality
- `Fab_Notification.cs`: Fabric notification handling
- `PhotoEditCore.cs`: Photo editing functionality
- `PlaywrightCore.cs`: Web automation with Playwright
- `RenameCore.cs`: File renaming functionality

#### View/
Contains the UI views implemented in XAML:

- `About.xaml`: About page
- `Clear.xaml`: Clear functionality page
- `Compile.xaml`: Compile functionality page
- `ProjectCompress.xaml`: Project compression page
- `QuickAccess.xaml`: Quick access page
- `Rename.xaml`: Rename functionality page
- `Settings.xaml`: Settings page
- `Templates.xaml`: Templates page
- `Terminal.xaml`: Terminal integration page

##### DialogContent/
Contains content for dialog windows:
- `Add_Categories.xaml`: Add categories dialog
- `Add_DialogContent.xaml`: Generic add dialog
- `Delete_DialogContent.xaml`: Delete confirmation dialog
- `ImageEdit.xaml`: Image editing dialog
- `ProgressInfo.xaml`: Progress information dialog

#### ViewModel/
Contains the view models that connect the views to the models:

- `AboutViewModel.cs`: View model for About page
- `AddCategoriesViewModel.cs`: View model for add categories dialog
- `ClearViewModel.cs`: View model for Clear page
- `CompileViewModel.cs`: View model for Compile page
- `ImageEditViewModel.cs`: View model for image editing dialog
- `MainWindowViewModel.cs`: View model for main window
- `ProjectCompressViewModel.cs`: View model for project compression page
- `QuickAccessViewModel.cs`: View model for quick access page
- `RenameViewModel.cs`: View model for rename page
- `SettingsViewModel.cs`: View model for settings page
- `TemplatesViewModel.cs`: View model for templates page

## Key Architectural Components

### MVVM Implementation

UNREAL-GUI uses the CommunityToolkit.Mvvm framework for its MVVM implementation, which provides attributes to simplify view model development:

- `[ObservableProperty]`: Automatically generates INotifyPropertyChanged implementation for properties
- `[RelayCommand]`: Automatically generates ICommand implementation for methods

### Navigation System

The application uses a tag-based navigation system, implemented in `MainWindowViewModel.cs`:

- Pages are identified by tags (e.g., "Compile", "Rename")
- The `NavigateToPage` command handles navigation between pages
- Navigation history is maintained for back functionality

### Settings Management

Settings are managed through a combination of:

- `Properties.Settings.Default`: Application settings stored in a .settings file
- `JsonConfig.cs`: JSON-based configuration for Unreal Engine paths and other dynamic settings
- `IniConfig.cs`: INI-based configuration for additional settings

## Next Steps

- [Card Design](Card-Design.md): Learn about the card-based UI design
- [Converters](Converters.md): Reference all available value converters
- [Commands](Commands.md): Explore the command-line tools

# Getting Started with the Syncfusion Blazor File Upload Component

## Overview

This sample demonstrates the Syncfusion [Blazor File Upload](https://www.syncfusion.com/blazor-components/blazor-file-upload) component in a .NET 10 Blazor Web App (Interactive Server render mode). The project showcases how to upload single or multiple files, apply file validation, and perform file save and remove operations. It provides a practical reference for developers building document upload workflows, content submission portals, and file management scenarios in Blazor applications.

## Key Features

- Demonstrates the Syncfusion Blazor File Upload (`SfUploader`) component.
- Restricts uploads to specific document formats using the `AllowedExtensions` property:
  - `.pdf`
  - `.docx`
  - `.xls`
  - `.xlsx`
- Validates file size during selection using:
  - `MinFileSize="1000"` (1 KB minimum)
  - `MaxFileSize="1000000"` (1 MB maximum)
- Enables automatic upload processing with the `AutoUpload="true"` property.
- Handles file selection and upload through the `ValueChange` event (`OnChange` method).
- Saves uploaded files directly to the application's `wwwroot` directory using `FileStream` and `OpenReadStream()`.
- Supports client-side file removal through the `OnRemove` event (`OnRemove` method).
- Deletes previously uploaded files from the `wwwroot` directory when users remove files from the uploader.
- Uses the `BeforeRemove` event to configure removal behavior by setting `args.PostRawFile = false`.
- Includes a server-side API controller (`SampleDataController`) demonstrating upload and delete operations through:
  - `Save(IList<IFormFile> UploadFiles)`
  - `Remove(string UploadFiles)`
- Contains a commented `UploaderAsyncSettings` configuration illustrating how to connect the uploader to API endpoints:
  - `api/SampleData/Save`
  - `api/SampleData/Remove`

## Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) or later
- [Visual Studio 2022](https://visualstudio.microsoft.com/vs/) version 17.14 or later, or [Visual Studio Code](https://code.visualstudio.com/) with the C# Dev Kit extension

## How to Run the Project

**Visual Studio 2022**

1. Clone or download this repository.
2. Open the `BlazorFileUpload.sln` solution file.
3. Restore NuGet packages when prompted.
4. Ensure the `BlazorFileUpload` project is selected as the startup project.
5. Build the solution.
6. Run the application using `Ctrl+F5`.

**Visual Studio Code**

1. Open the repository folder in Visual Studio Code.
2. Open the integrated terminal.
3. Run the following commands:

```bash
dotnet restore
dotnet run
```

4. Open the local URL displayed in the terminal after the application starts.

## Project Structure

- `Components/Pages/Index.razor` - Main sample page demonstrating the `SfUploader` component, file validation, local file saving, and file removal functionality.
- `Data/SampleDataController.cs` - ASP.NET Core Web API controller containing:
  - `Save()` method for uploading and storing files.
  - `Remove()` method for deleting uploaded files.
- `Data/WeatherForecast.cs` and `Data/WeatherForecastService.cs` - Default Blazor template model and service included with the project.

## Support and Feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- Documentation: https://blazor.syncfusion.com/documentation/file-upload/getting-started
- Online examples: https://blazor.syncfusion.com/demos/file-upload/default-functionalities

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.

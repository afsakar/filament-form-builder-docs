# Filament Form Builder

[![PHP](https://img.shields.io/badge/PHP-8.3%2B-blue)](https://php.net)
[![Laravel](https://img.shields.io/badge/Laravel-12.x-red)](https://laravel.com)
[![Filament](https://img.shields.io/badge/Filament-4.x-orange)](https://filamentphp.com)
[![Livewire](https://img.shields.io/badge/Livewire-3.x-pink)](https://livewire.laravel.com)

<div style="text-align: center;">
<img src="https://raw.githubusercontent.com/afsakar/filament-form-builder-docs/refs/heads/main/assets/cover.png" alt="Filament Form Builder Logo" />
</div>

A powerful, flexible form builder package for FilamentPHP that enables you to create, manage, and process dynamic forms with advanced features including custom field types, email templates, bulk sending capabilities, and comprehensive submission tracking.

## Overview

Filament Form Builder is a comprehensive solution for building and managing forms within the FilamentPHP ecosystem. It provides a visual form builder interface, customizable field types, advanced email templating, and robust submission management.

### Key Features

- **Visual Form Builder**: Intuitive drag-and-drop interface for creating forms with sections and fields
- **Multiple Form Types**: Support for both site-facing and panel forms
- **Custom Field Types**: 12+ built-in field types with extensibility for custom fields
- **Advanced Email System**: 
  - Visual email template builder with block-based design
  - Bulk email sending with chunk processing
  - **CSV Email Import**: Import email addresses from CSV files with automatic validation
  - **Email Tracking**: Track opens, engagement, and analytics with automatic tracking pixels
  - Queue support for optimized performance
  - Custom email blocks
  - **Template Snapshot**: Automatic preservation of email templates at send/submission time
- **Submission Management**: Track, view, and manage form submissions with metadata
- **File Handling**: Upload and manage file submissions with Spatie Media Library integration
- **Events & Listeners**: Comprehensive event system for form submissions and email sending
- **Form Sends**: Send templated emails to multiple recipients with tracking
- **Extensible Architecture**: Create custom field types and email blocks using artisan commands
- **Validation**: Built-in validation with customizable rules per field type
- **Responsive**: Works seamlessly on desktop and mobile devices
- **Data Integrity**: Template snapshot feature ensures sent emails remain consistent even after template changes
- **Analytics Widgets**: Comprehensive dashboard widgets for submission and send tracking with charts and statistics
- **Localization**: Full internationalization support with English and Turkish translations (easily extendable to other languages)

### Built-in Field Types

- Text
- Textarea
- Email
- Number
- Phone
- URL
- Date
- Select (single/multiple)
- Radio
- Checkbox
- File Upload
- Hidden

### Built-in Email Blocks

- Text Block
- Heading Block
- Button Block
- Image Block
- Divider Block
- Spacer Block
- Submission Data Block
- Files Block

## Requirements

- PHP 8.2 or higher
- Laravel 12.0 or higher
- FilamentPHP 4.0 or higher
- Spatie Laravel Media Library

## Installation

### 1. Install the Package

This package requires a valid license to use.
You can get your license here: [Filament Form Builder](https://afsakar.lemonsqueezy.com/checkout/buy/fe53daf2-14d2-4e1d-b2d8-7edf794f56c7)

To install you'll need to add the repository to your composer.json file:

```bash
{
    "repositories": [
        {
            "type": "composer",
            "url": "https://satis.afsakar.com"
        }
    ]
}
```

Once the repository has been added to the composer.json file, you can install Filament Form builder like any other composer package using the composer require command:

```bash
composer require afsakar/filament-form-builder
```

You will be prompted to provide your username and password. The username will be the email address and the password will be equal to your license key.

```bash
Loading composer repositories with package information
Authentication required (satis.afsakar.com):
Username: [license-email]
Password: [license-key]
```
Next, add the plugin's views to your custom theme in your theme.css file:

```css
@source '../../../../vendor/afsakar/filament-form-builder/resources/views/**/*.blade.php';
@source '../../../../vendor/afsakar/filament-form-builder/src/**/*.php';
```
Afterward, run `npm run build` or `yarn build` to compile assets.

### 2. Publish Configuration

Publish the configuration file:

```bash
php artisan vendor:publish --tag="form-builder-config"
```

### 3. Publish Migrations

Publish the migration files:

```bash
php artisan vendor:publish --tag="form-builder-migrations"
```

### 4. Publish Render Type Images

Publish the render type images used in the form builder:

```bash
php artisan vendor:publish --tag="form-builder-images"
```

Publish Spatie Media Library migrations if you haven't done so:

```bash
php artisan vendor:publish --provider="Spatie\MediaLibrary\MediaLibraryServiceProvider" --tag="medialibrary-migrations"
```

### 4. Run Migrations

Execute the migrations to create the necessary database tables:

```bash
php artisan migrate
```

This will create all necessary tables including:
- Core form builder tables (forms, sections, fields)
- Submission and send tracking tables
- Template snapshot columns for data integrity
- Media library tables for file uploads

The package includes backfill migrations that automatically populate template snapshots for any existing records.

### 5. Publish Views (Optional)

If you want to customize the views:

```bash
php artisan vendor:publish --tag="form-builder-views"
```

### 6. Register the Plugin

Register the plugin in your Filament Panel provider (typically `app/Providers/Filament/AdminPanelProvider.php`):

```php
use Afsakar\FilamentFormBuilder\FilamentFormBuilderPlugin;

public function panel(Panel $panel): Panel
{
    return $panel
        // ...
        ->plugins([
            FilamentFormBuilderPlugin::make(),
        ]);
}
```

Add styles to your `theme.css` file and run `npm run build` to compile your assets.

```css
@source '../../../../vendor/afsakar/filament-form-builder/resources/views/**/*.blade.php';
@source '../../../../vendor/afsakar/filament-form-builder/src/**/*.php';
```

### 7. Configure Environment Variables (Optional)

Add these variables to your `.env` file to customize email queue settings:

```env
FORM_BUILDER_EMAIL_CHUNK_SIZE=50
FORM_BUILDER_EMAIL_CHUNK_DELAY=5
FORM_BUILDER_EMAIL_QUEUE=default
```

## Configuration

The configuration file `config/form-builder.php` allows you to customize various aspects:

### Models

You can override the default models:

```php
'models' => [
    'form' => \Afsakar\FilamentFormBuilder\Models\Form::class,
    'form_section' => \Afsakar\FilamentFormBuilder\Models\FormSection::class,
    'form_field' => \Afsakar\FilamentFormBuilder\Models\FormField::class,
    'form_submission' => \Afsakar\FilamentFormBuilder\Models\FormSubmission::class,
    'form_send' => \Afsakar\FilamentFormBuilder\Models\FormSend::class,
    'email_template' => \Afsakar\FilamentFormBuilder\Models\EmailTemplate::class,
],
```

### Sender Model

Define the model used for tracking who sends bulk emails:

```php
'sender' => \App\Models\User::class,
```

### Number Prefixes

Customize unique number prefixes for submissions and sends:

```php
'number_prefix' => [
    'submission' => 'SUB-',
    'send' => 'SEND-',
],
```

### Email Queue Settings

Configure email sending performance:

```php
'email_chunk_size' => 50,        // Number of emails per chunk
'email_chunk_delay' => 5,        // Seconds between chunks
'email_queue' => 'default',      // Queue name
```

### Custom Field Types

Register your custom field types:

```php
'field_types' => [
    \App\FormFields\CustomField::class,
],
```

### Custom Email Blocks

Register your custom email blocks:

```php
'email_blocks' => [
    \App\EmailBlocks\CustomBlock::class,
],
```

### Icons

Customize field type icons:

```php
'icons' => [
    'field_types' => [
        'text' => Heroicon::OutlinedPencil,
        'email' => Heroicon::OutlinedEnvelope,
        // ...
    ],
],
```

## Usage

### Creating a Form

1. Navigate to **Forms** in your Filament admin panel
2. Click **New Form**
3. Fill in the form details:
   - **Title**: Name of your form
   - **Slug**: URL-friendly identifier
   - **Type**: Site (public) or Panel (admin)
   - **Description**: Optional description
   - **Status**: Draft, Active, or Inactive
   - **Email Template**: Optional template for submission notifications

<div style="text-align: center;">
    <img src="https://raw.githubusercontent.com/afsakar/filament-form-builder-docs/refs/heads/main/assets/sc-1.png" alt="Form Builder Screenshot"/>
</div>

### Adding Sections and Fields

1. After creating a form, add sections to organize your fields
2. Within each section, add fields:
   - Select field type
   - Configure field properties
   - Set validation rules
   - Customize appearance

### Conditional Visibility

You can make any field conditionally visible based on other field values.

In the field edit modal:

1. Open the **Conditions** tab
2. Enable **Conditional Visibility**
3. Choose match logic:
   - **All rules must match** (`all`)
   - **At least one rule must match** (`any`)
4. Add one or more rules (`field`, `operator`, `value`)

Supported operators:

- `equals`, `not_equals`
- `contains`, `not_contains`
- `in`, `not_in` (comma-separated values)
- `is_empty`, `is_not_empty`
- `greater_than`, `greater_or_equal`, `less_than`, `less_or_equal`

Notes:

- Existing forms are fully backward-compatible. If a field has no condition, behavior is unchanged.
- Hidden conditional fields are not dehydrated and are not validated as required until visible.

Programmatic example (`form_fields.configuration`):

```json
{
  "visibility_condition": {
    "enabled": true,
    "logic": "all",
    "rules": [
      { "field": "account_type", "operator": "equals", "value": "business" },
      { "field": "employee_count", "operator": "greater_than", "value": "10" }
    ]
  }
}
```

### Rendering a Form

For site-facing forms, use the Livewire component in your Blade template:

```blade
<livewire:form-renderer form-slug="contact-form" />
```

Or include it in your layout:

```blade
@livewire('form-renderer', ['formSlug' => 'contact-form'])
```

### Form Submissions

View and manage form submissions:

1. Navigate to **Form Submissions**
2. View submission details including:
   - Unique number
   - Form name
   - Submission data
   - Metadata (IP, user agent, timestamp)
   - Uploaded files
3. Mark submissions as read/unread
4. Export submission data

<div style="text-align: center;">
    <img src="https://raw.githubusercontent.com/afsakar/filament-form-builder-docs/refs/heads/main/assets/sc-2.png" alt="Form Submissions Screenshot" style="width: 99.5%"/>
    <img src="https://raw.githubusercontent.com/afsakar/filament-form-builder-docs/refs/heads/main/assets/sc-6.png" alt="Form Submissions Screenshot 2" style="width: 49.5%"/>
    <img src="https://raw.githubusercontent.com/afsakar/filament-form-builder-docs/refs/heads/main/assets/sc-8.png" alt="Form Submissions Screenshot 3" style="width: 49.5%"/>
</div>

### Email Templates

Create reusable email templates with a visual block builder:

1. Navigate to **Email Templates**
2. Create a new template
3. Add blocks to design your email:
   - Text blocks for content
   - Heading blocks for titles
   - Button blocks for CTAs
   - Submission data blocks to display form data
   - File blocks for attachments
   - And more...

<div style="text-align: center;">
    <img src="https://raw.githubusercontent.com/afsakar/filament-form-builder-docs/refs/heads/main/assets/sc-3.png" alt="Email Template Builder Screenshot" style="width: 49.5%"/>
    <img src="https://raw.githubusercontent.com/afsakar/filament-form-builder-docs/refs/heads/main/assets/sc-7.png" alt="Email Template Builder Screenshot 2" style="width: 49.5%"/>
</div>

### Bulk Email Sending (Form Sends)

Send templated emails to multiple recipients:

1. Navigate to **Form Sends**
2. Click **New Send**
3. Select an email template
4. Add recipients (comma-separated or one per line)
5. Customize subject and additional data
6. Send immediately or queue for processing

The system automatically chunks large recipient lists for optimal performance.

<div style="text-align: center;">
    <img src="https://raw.githubusercontent.com/afsakar/filament-form-builder-docs/refs/heads/main/assets/sc-4.png" alt="Form Sends Screenshot" style="width: 49.5%"/>
    <img src="https://raw.githubusercontent.com/afsakar/filament-form-builder-docs/refs/heads/main/assets/sc-9.png" alt="Create Form Send Screenshot" style="width: 49.5%"/>
</div>

#### CSV Email Import

Quickly import multiple email addresses from CSV files:

**Supported Formats:**
- Simple list (one email per line)
- CSV with "email" header column
- Multi-column CSV (automatically detects email column)

**Features:**
- Automatic email validation
- Duplicate removal
- Merge with existing recipients
- Real-time import feedback
- Smart error handling
- Maximum 5MB file size

**Usage:**
1. On the Form Send creation page, locate the **CSV File** upload field
2. Upload your CSV file (drag & drop or click to browse)
3. Emails are automatically imported and added to the Recipients field
4. Review the imported emails and make any manual adjustments
5. Complete the form and send

**Example CSV Formats:**

Simple list:
```csv
john@example.com
jane@example.com
bob@example.com
```

With header:
```csv
email
john@example.com
jane@example.com
```

Multi-column (email column auto-detected):
```csv
name,email,company
John Doe,john@example.com,ACME Corp
Jane Smith,jane@example.com,Tech Inc
```

#### Email Tracking & Analytics

Track email opens and engagement with powerful analytics:

**Tracking Features:**
- **Open Tracking**: Know when recipients open your emails
- **Open Count**: See how many times each email was opened
- **Open Rate**: Calculate engagement percentage automatically
- **IP & User Agent**: Track who opened from where
- **First & Last Open**: See when emails were first and last opened
- **Real-time Updates**: Tracking updates automatically when emails are opened

**How It Works:**
1. When you send emails, each recipient gets a unique tracking token
2. A 1x1 transparent tracking pixel is automatically added to emails
3. When a recipient opens the email, the pixel is loaded
4. The system records the open event with timestamp, IP, and user agent
5. View detailed statistics in the Form Sends list and recipient modal

**UI Features:**
- **Open Rate Column**: See engagement at a glance (colored badges)
  - 🟢 Green: ≥80% opened
  - 🟡 Yellow: 50-79% opened
  - 🔴 Red: <50% opened
  - ⚪ Gray: 0% opened
- **Recipient List Modal**: 
  - View all recipients with their open status
  - Search and filter recipients
  - See individual open counts ("Opened 3x")
  - View last opened timestamp
  - Copy email addresses with one click

**Analytics Dashboard:**
```
Total Recipients: 500
Opened: 350
Open Rate: 70%
```

**Privacy Note:** Email tracking uses standard industry practices (tracking pixels) and should be disclosed in your privacy policy. Recipients can disable image loading in their email client to opt out of tracking.

## Extending the Package

### Creating Custom Field Types

Generate a new field type using the artisan command:

```bash
php artisan make:field-type CustomField --icon=heroicon-o-star
```

This creates a new field type class in `app/FormFields/CustomFieldField.php`. Implement the required methods:

```php
<?php

namespace App\FormFields;

use Afsakar\FilamentFormBuilder\FieldTypes\AbstractFieldType;
use Filament\Forms\Components\Field;
use Filament\Forms\Components\TextInput;

class CustomFieldField extends AbstractFieldType
{
    public function getIdentifier(): string
    {
        return 'customfield';
    }

    public function getLabel(): string
    {
        return 'Custom Field';
    }

    public function getIcon(): \BackedEnum|string
    {
        return 'heroicon-o-star';
    }

    public function getConfigurationSchema(): array
    {
        return [
            TextInput::make('custom_option')
                ->label('Custom Option')
                ->default('default_value'),
        ];
    }

    public function getDefaultConfiguration(): array
    {
        return [
            'custom_option' => 'default_value',
        ];
    }

    public function getValidationRules(array $configuration, bool $isRequired): array
    {
        $rules = $this->getBaseRules($isRequired);
        
        // Add custom validation rules
        $rules[] = 'string';
        $rules[] = 'max:255';
        
        return $rules;
    }

    public function getFilamentComponent(
        string $name,
        string $label,
        array $configuration,
        bool $isRequired,
        ?string $placeholder = null,
        ?string $helpText = null,
        ?int $columnSpan = 1
    ): Field {
        $component = TextInput::make($name);
        
        return $this->applyCommonProperties(
            $component,
            $label,
            $isRequired,
            $placeholder,
            $helpText
        );
    }
}
```

Register the field type in `config/form-builder.php`:

```php
'field_types' => [
    \App\FormFields\CustomFieldField::class,
],
```

### Creating Custom Email Blocks

Generate a new email block using the artisan command:

```bash
php artisan make:email-block CustomBlock --icon=heroicon-o-cube
```

This creates:
- A block class in `app/EmailBlocks/CustomBlockBlock.php`
- A view file in `resources/views/email-blocks/custom-block.blade.php`

Implement the block class:

```php
<?php

namespace App\EmailBlocks;

use Afsakar\FilamentFormBuilder\EmailBlocks\AbstractEmailBlock;
use Filament\Forms\Components\ColorPicker;
use Filament\Forms\Components\Textarea;

class CustomBlockBlock extends AbstractEmailBlock
{
    public static function getIdentifier(): string
    {
        return 'custom-block';
    }

    public static function getLabel(): string
    {
        return 'Custom Block';
    }

    public static function getIcon(): \BackedEnum|string
    {
        return 'heroicon-o-cube';
    }

    public static function getSchema(): array
    {
        return [
            Textarea::make('content')
                ->label('Content')
                ->required()
                ->rows(3),
            ColorPicker::make('background_color')
                ->label('Background Color')
                ->default('#ffffff'),
        ];
    }

    public static function getDefaultData(): array
    {
        return [
            'content' => 'Custom block content',
            'background_color' => '#ffffff',
        ];
    }

    public static function getView(): string
    {
        return 'email-blocks.custom-block';
    }
}
```

Customize the view (`resources/views/email-blocks/custom-block.blade.php`):

```blade
<div style="background-color: {{ $background_color ?? '#ffffff' }}; padding: 20px; margin: 10px 0;">
    <div style="font-size: 16px; line-height: 1.5;">
        {!! nl2br(e($content ?? '')) !!}
    </div>
</div>
```

Register the email block in `config/form-builder.php`:

```php
'email_blocks' => [
    \App\EmailBlocks\CustomBlockBlock::class,
],
```

## Events

The package fires several events that you can listen to:

### FormSubmitted

Fired when a form is submitted:

```php
use Afsakar\FilamentFormBuilder\Events\FormSubmitted;
use Illuminate\Support\Facades\Event;

Event::listen(FormSubmitted::class, function (FormSubmitted $event) {
    $submission = $event->submission;
    // Your custom logic
});
```

### EmailSent

Fired when an email is sent:

```php
use Afsakar\FilamentFormBuilder\Events\EmailSent;
use Illuminate\Support\Facades\Event;

Event::listen(EmailSent::class, function (EmailSent $event) {
    $formSend = $event->formSend;
    // Your custom logic
});
```

### FormSendCreated

Fired when a bulk email send is created:

```php
use Afsakar\FilamentFormBuilder\Events\FormSendCreated;
use Illuminate\Support\Facades\Event;

Event::listen(FormSendCreated::class, function (FormSendCreated $event) {
    $formSend = $event->formSend;
    // Your custom logic
});
```

## Testing

The package includes comprehensive test coverage using Pest PHP.

### Running Tests

Run all tests:

```bash
composer test
```

### Running Specific Tests

Run only feature tests:

```bash
vendor/bin/pest tests/Feature
```

Run only unit tests:

```bash
vendor/bin/pest tests/Unit
```

### Writing Tests

Example test structure:

```php
use Afsakar\FilamentFormBuilder\Models\Form;
use Afsakar\FilamentFormBuilder\Services\FormSubmissionService;

it('can submit a form', function () {
    $form = Form::factory()->create([
        'type' => 'site',
        'is_active' => true,
    ]);
    
    $service = app(FormSubmissionService::class);
    
    $submission = $service->submit($form, [
        'name' => 'John Doe',
        'email' => 'john@example.com',
    ]);
    
    expect($submission)->toBeInstanceOf(\Afsakar\FilamentFormBuilder\Models\FormSubmission::class);
    expect($submission->data['name'])->toBe('John Doe');
});
```

### Code Quality

Run PHPStan analysis:

```bash
composer analyse
```

Run Laravel Pint (code formatting):

```bash
composer lint
```

## Database Structure

The package creates the following tables:

- **forms**: Main form definitions
- **form_sections**: Form sections for organizing fields
- **form_fields**: Individual form fields with configuration
- **form_submissions**: User-submitted form data with template snapshot support
- **form_sends**: Bulk email sending records with template snapshot support
- **email_templates**: Reusable email templates
- **media**: File uploads (via Spatie Media Library)


## API Reference

### Services

#### FormSubmissionService

Handles form submission processing:

```php
$service = app(\Afsakar\FilamentFormBuilder\Services\FormSubmissionService::class);

// Submit a form
$submission = $service->submit($form, $data);

// Submit using DTO
$submission = $service->submitFromDto($formSubmissionData);
```

#### FormSendService

Handles bulk email sending:

```php
$service = app(\Afsakar\FilamentFormBuilder\Services\FormSendService::class);

// Send to multiple recipients
$service->sendToMultipleRecipients($emailTemplate, $recipients, $subject, $data);
```

#### FormRenderService

Renders form components:

```php
$service = app(\Afsakar\FilamentFormBuilder\Services\FormRenderService::class);

// Get form components
$components = $service->getFormComponents($form);
```

#### FieldTypeRegistry

Manages field type registration:

```php
$registry = app(\Afsakar\FilamentFormBuilder\Services\FieldTypeRegistry::class);

// Get all field types
$fieldTypes = $registry->all();

// Get specific field type
$fieldType = $registry->get('text');
```

## Advanced Usage

### Template Snapshot System

The package automatically preserves email templates at the time of sending or submission. This ensures data integrity and audit compliance.

#### How It Works

When a form is submitted or an email is sent, the package creates a snapshot of the associated email template, including:
- Template name
- Template subject (for submissions)
- Template content (HTML)
- Template content blocks (block builder configuration)
- Template settings (colors, logo, custom CSS, etc.)

#### Benefits

- **Data Integrity**: Emails always display with their original template, even after template modifications
- **Audit Trail**: Complete historical record of sent communications
- **Template Freedom**: Update templates without affecting past records
- **Legal Compliance**: Maintain accurate records of all communications

#### Automatic Behavior

```php
// When creating a submission - snapshot is automatic
$service = app(\Afsakar\FilamentFormBuilder\Services\FormSubmissionService::class);
$submission = $service->submit($form, $data);
// Template snapshot is automatically saved with the submission

// When sending emails - snapshot is automatic
$service = app(\Afsakar\FilamentFormBuilder\Services\FormSendService::class);
$formSend = $service->sendEmailFromDto($dto);
// Template snapshot is automatically saved with the send record
```

#### Rendering with Snapshot

When previewing or sending emails, the system automatically uses the snapshot if available:

```php
// In PreviewFormSubmissionAction
if ($submission->template_content_blocks || $submission->template_content) {
    // Uses snapshot - preserves original template
    $snapshotTemplate = new EmailTemplate([...]);
} else {
    // Falls back to current template for old records
}
```

### Custom Form Processing

Implement the `CanProcessSubmission` contract to add custom processing logic:

```php
use Afsakar\FilamentFormBuilder\Contracts\CanProcessSubmission;
use Afsakar\FilamentFormBuilder\Models\FormSubmission;

class CustomProcessor implements CanProcessSubmission
{
    public function process(FormSubmission $submission): void
    {
        // Your custom logic
        // e.g., send to external API, trigger workflows, etc.
    }
}
```

### Programmatic Form Creation

Create forms programmatically:

```php
use Afsakar\FilamentFormBuilder\Models\Form;
use Afsakar\FilamentFormBuilder\Models\FormSection;
use Afsakar\FilamentFormBuilder\Models\FormField;

$form = Form::create([
    'title' => 'Contact Form',
    'slug' => 'contact-form',
    'type' => 'site',
    'status' => 'active',
    'is_active' => true,
]);

$section = $form->sections()->create([
    'title' => 'Personal Information',
    'grid_columns' => 2,
    'order' => 1,
]);

$section->fields()->create([
    'type' => 'text',
    'name' => 'name',
    'label' => 'Full Name',
    'is_required' => true,
    'order' => 1,
]);

$section->fields()->create([
    'type' => 'email',
    'name' => 'email',
    'label' => 'Email Address',
    'is_required' => true,
    'order' => 2,
]);
```

### Queue Configuration

For high-volume email sending, configure a dedicated queue:

```php
// config/queue.php
'connections' => [
    'form-emails' => [
        'driver' => 'redis',
        'connection' => 'default',
        'queue' => 'form-emails',
        'retry_after' => 90,
    ],
],
```

Update your `.env`:

```env
FORM_BUILDER_EMAIL_QUEUE=form-emails
```

Run the queue worker:

```bash
php artisan queue:work --queue=form-emails
```

## Widgets

The package includes comprehensive analytics widgets for tracking form submissions and sent emails. All widgets are automatically registered and available for use.

### Available Widgets

<div style="text-align: center;">
    <img src="https://raw.githubusercontent.com/afsakar/filament-form-builder-docs/refs/heads/main/assets/sc-2.png" alt="Widgets Overview Screenshot" style="width: 49.5%;"/>
    <img src="https://raw.githubusercontent.com/afsakar/filament-form-builder-docs/refs/heads/main/assets/sc-4.png" alt="Widgets Overview Screenshot 2" style="width: 49.5%;"/>
</div>

#### 1. FormSubmissionStatsWidget
Displays key statistics about form submissions with interactive charts:
- Total submissions (all time with 7-day trend chart)
- Today's submissions
- Weekly submissions with percentage change
- Unread submissions count

#### 2. FormSendStatsWidget
Displays key statistics about sent forms:
- Total sent forms (all time with 7-day trend chart)
- Today's sent forms
- Monthly sent forms with percentage change
- Total recipients reached

#### 3. FormSubmissionsChartWidget
Interactive line chart showing submission trends with multiple time range filters:
- Last 7 days
- Last 30 days
- Last 3 months (weekly aggregation)
- This year (monthly aggregation)

#### 4. FormSubmissionsByFormWidget
Bar chart displaying submission counts per form (top 10 active forms with color-coded bars).

#### 5. LatestFormSubmissionsWidget
Table widget showing the 5 most recent submissions with quick view actions.

#### 6. LatestFormSendsWidget
Table widget showing the 5 most recent sent forms with quick view actions.

### Using Widgets on Resource Pages

Widgets are automatically displayed on their respective resource list pages:

```php
// In ListFormSubmissions.php
protected function getHeaderWidgets(): array
{
    return [
        FormSubmissionStatsWidget::class,
        FormSubmissionsChartWidget::class,
        FormSubmissionsByFormWidget::class,
    ];
}
```

### Using Widgets on Dashboard

To display widgets on your Filament dashboard, add them to your dashboard configuration:

```php
// In your Dashboard page
use Afsakar\FilamentFormBuilder\Filament\Widgets\FormSubmissionStatsWidget;
use Afsakar\FilamentFormBuilder\Filament\Widgets\FormSendStatsWidget;
use Afsakar\FilamentFormBuilder\Filament\Widgets\LatestFormSubmissionsWidget;

protected function getHeaderWidgets(): array
{
    return [
        FormSubmissionStatsWidget::class,
        FormSendStatsWidget::class,
    ];
}

protected function getFooterWidgets(): array
{
    return [
        LatestFormSubmissionsWidget::class,
    ];
}
```

### Customizing Widgets

You can customize widgets by extending them:

```php
use Afsakar\FilamentFormBuilder\Filament\Widgets\FormSubmissionStatsWidget;

class CustomSubmissionStats extends FormSubmissionStatsWidget
{
    protected static ?int $sort = 10;
    
    protected function getStats(): array
    {
        $stats = parent::getStats();
        
        // Add your custom stats
        $stats[] = Stat::make('Custom Metric', $value)
            ->description('Custom description')
            ->color('info');
            
        return $stats;
    }
}
```

## Troubleshooting

### Forms Not Appearing
- Verify `is_active` is set to `true`

### File Uploads Not Working

- Ensure Spatie Media Library is properly configured
- Check storage permissions: `php artisan storage:link`
- Verify disk configuration in `config/filesystems.php`

### Emails Not Sending

- Check queue configuration and ensure workers are running
- Verify email credentials in `.env`
- Check the `failed_jobs` table for errors

### Performance Issues with Large Recipient Lists

- Reduce `FORM_BUILDER_EMAIL_CHUNK_SIZE`
- Increase `FORM_BUILDER_EMAIL_CHUNK_DELAY`
- Use a dedicated queue for form emails

## Security

If you discover any security-related issues, please email afsakarr@gmail.com instead of using the issue tracker.

## Credits

- [Azad Furkan ŞAKAR](https://github.com/afsakar)
- [All Contributors](../../contributors)

## Support

If you have a question, bug or feature request, please e-mail me at [afsakarr@gmail.com](mailto:afsakarr@gmail.com) Love to hear from you!

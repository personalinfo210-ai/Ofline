# Employee Work Tracking System

## Overview

This is a multi-tab employee work tracking application built with vanilla HTML, CSS, and JavaScript. The system manages employee work entries, tracks payments (salary, advances, remaining balances), and allows data editing with automatic movement between tabs based on payment status. Data is stored locally using IndexedDB for offline functionality, with optional submission to Google Sheets for permanent record-keeping. The application supports multiple languages (English and Gujarati) and includes CSV export capabilities.

## Recent Changes

### October 2, 2025
- **Initial Implementation**: Built complete multi-tab employee work tracking system
- **Bug Fix**: Fixed SR No auto-increment logic to correctly handle optional prefix settings. The system now properly extracts the numeric suffix from the last token when parsing SR numbers, supporting both formats:
  - Without prefix: `20251002-001`
  - With prefix: `EMP-20251002-001`
- **Features Implemented**:
  - Three-tab interface (Form, Search Data, Edited Data)
  - Auto-incrementing SR numbers with customizable prefix
  - IndexedDB persistent storage with two separate stores
  - Automatic data transfer based on remaining balance (0.0 → Edited Data, >0.0 → Search Data)
  - Google Sheets integration for final data submission
  - Settings menu with prefix configuration, language toggle, and CSV export
  - Multi-language support (English & Gujarati)
  - SweetAlert2 notifications for user feedback

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Pure Vanilla JavaScript**: No frameworks (React, Vue, jQuery) are used, only native JavaScript DOM manipulation and APIs
- **Bootstrap 5.3.0**: UI component framework for responsive design and pre-styled components
- **Bootstrap Icons**: Icon library for visual elements
- **Tab-based Navigation**: Three primary tabs organize different workflow stages:
  1. **Form Tab**: New entry creation
  2. **Search Data Tab**: View, search, edit, and delete entries with outstanding balances
  3. **Edited Data Tab**: Entries with zero remaining balance, ready for final submission

### Data Storage Architecture
- **IndexedDB**: Client-side database for persistent local storage of all employee work entries
- **Separate Storage Zones**: Data automatically moves between "active" (Search Data) and "completed" (Edited Data) storage based on remaining balance status
- **Automatic Data Migration**: When remaining balance becomes 0.0, entries automatically transfer from Search Data to Edited Data tab; when balance increases above 0.0 during editing, entries return to Search Data tab

### Key Business Logic
- **Auto-incrementing SR Numbers**: Format `yyyymmdd-001` with customizable prefix, automatically increments daily
- **Balance Tracking**: Calculates remaining balance as `Salary - (Advance + Other Advance + Received)`
- **State-based Visibility**: Entries only appear in appropriate tabs based on their payment completion status
- **Form Behavior**: After submission, only employee name field clears; other fields retain values for quick repeated entries

### Application Settings
- **SR Number Prefix**: Customizable prefix for serial numbers
- **Multi-language Support**: English and Gujarati language options with complete UI translation
- **Settings Persistence**: User preferences stored and retrieved from IndexedDB

### Data Export & Integration
- **CSV Export**: Client-side generation of CSV files from selected date ranges
- **Google Sheets Integration**: Form submissions can be pushed to Google Sheets via Apps Script webhook for permanent cloud backup

### Form Fields Schema
Employee work entries contain:
- Date
- SR No (auto-generated)
- Employee Name
- Gender
- Duty Time (Morning/Evening/Full Day/Full Night)
- Crops Name
- Farm Name
- Working Types
- Farmers Name
- Village Name
- Salary (amount)
- Advance (amount)
- Other Advance (amount)
- Received (amount)
- Remaining (auto-calculated)
- Other Information (notes)

### UI/UX Patterns
- **Modal Dialogs**: Settings and edit operations use Bootstrap modals
- **Inline Actions**: Edit and Delete buttons in data tables
- **Date Range Search**: Filter entries by date range in Search Data tab
- **Visual Feedback**: Card-based layout with shadows, color-coded headers

## External Dependencies

### CDN Libraries
- **Bootstrap 5.3.0**: CSS and JavaScript from `cdn.jsdelivr.net` for UI components, grid system, and responsive utilities
- **Bootstrap Icons 1.11.1**: Icon font from `cdn.jsdelivr.net` for UI iconography

### Browser APIs
- **IndexedDB API**: Native browser database for client-side persistent storage
- **Fetch API**: HTTP requests for Google Sheets integration
- **FormData API**: Form data serialization for submissions
- **Blob & URL APIs**: Client-side CSV file generation and download

### Third-party Integrations
- **Google Apps Script**: Webhook endpoint at `script.google.com/macros/s/AKfycbyoW09-TR3IjB0Oe3hZ56Su_ML6G1MQe7sJVyKl70ffUZwicN-P6O9wv7bIsgKgYxPBtA/exec` for submitting completed entries to Google Sheets
  - Method: POST with FormData
  - Purpose: Permanent cloud backup of finalized employee work records
  - Trigger: Manual submission from Edited Data tab edit modal

### No Backend Requirements
- Application is entirely client-side with no server-side code
- All data persistence handled by browser's IndexedDB
- No database server (MySQL, PostgreSQL, MongoDB, etc.) required
- Google Sheets acts as optional external backup, not primary data store
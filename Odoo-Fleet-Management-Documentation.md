# Table of Contents
1. Introduction

1. Vehicle Manufacturers

   > View Manufacturers

   > Add a Manufacturer

1. Vehicle Models

   > Add a Model

   > Model Configuration

1. Model Categories

   > Add a New Category

1. Adding Vehicles

   > Vehicle Form Fields

   > Driver Management

1. Services & Maintenance

   > Create Service Records

   > Service Stages

1. Accident Management

   > Logging Accidents

   > Accident Reporting

1. Settings

   > Contract Alerts

   > Vehicle Request Limits

# 1. Introduction
Odoo’s **Fleet** app helps businesses manage company vehicles, including manufacturers, models, maintenance, accidents, and driver assignments. This documentation provides a step-by-step guide to setting up and managing fleet operations.

# 2. Vehicle Manufacturers
### View Manufacturers
1.  Go to **Fleet app** → **Configuration** → **Manufacturers**.

1.  By default, the **With Models** filter is applied. Remove it to see all manufacturers.

1.  Manufacturers are listed alphabetically with their logos and model counts.

### Add a Manufacturer
1. Click **New** (top-left).

1. Enter the **Name** of the manufacturer.

1. Upload a **logo** (optional).

1. Click **Save**.

# 3. Vehicle Models
### Add a Model
1. Navigate to **Fleet app** → **Configuration** → **Models**.

1. Click **New**.

1. Fill in the following details:

 * > **Model Name**: Enter the model (e.g., "X2").

 * >  **Manufacturer**: Select from the dropdown (or create a new one).

 * >  **Vehicle Type**: Choose Car or Bike.

 * >  **Category**: Assign a category (optional).

4. Click **Save**.

## Model Configuration
### Information Tab
* **Seats Number**: Passenger capacity.

* **Doors Number**: Number of doors.

* **Model Year**: Manufacturing year.

* **Trailer Hitch**: Check if applicable.

* **Fuel Type**: Select from dropdown (Diesel, Electric, etc.).

* **CO2 Emissions**: Enter in g/km.

* **Transmission**: Manual/Automatic.

* **Horsepower/Power**: Enter engine specs.

### Vendors Tab
* Add vendors where the vehicle can be purchased.

* Click **Add** to select existing vendors or **New** to create one.

# 4. Model Categories
### Add a New Category
1. Go to **Fleet app → Configuration → Categories**.

1. Click **New**.

1. Enter the category name (e.g., "SUV").

1. Click **Save**.

1. (Optional) Drag and reorder categories.

# 5. Adding Vehicles
### Vehicle Form Fields
1. Navigate to **Fleet app → Fleet → Vehicles**.

1. Click **New**.

1. Fill in:

 > **Model**: Select from dropdown (required).

 > **License Plate**: Enter registration number.

 > **Tags**: Assign tags (optional).

1. Click **Save**.

# Driver Management
### Assign a Driver
1. Under the **Driver** section:

 > Select an existing driver or click **Create and edit…**.

 > Enter driver details (name, contact info).

1. **Future Driver**: Assign if a change is planned.

1. **Assignment Date**: Set when the vehicle will be reassigned.

### Vehicle Details
* **Order Date**: When the vehicle was ordered.

* **Registration Date**: When it was registered.

* **Chassis Number (VIN)**: Unique identifier.

* **Last Odometer**: Current mileage.

* **Location**: Where the vehicle is stored.

# 6. Services & Maintenance
### Create Service Records
1. Go to **Fleet app → Fleet → Services**.

1. Click **New**.

1. Fill in:

 > **Service Type**: Select (e.g., "Oil Change").

 > **Vehicle**: Select the vehicle.

 > **Vendor**: Choose a service provider.

 > **Odometer Value**: Mileage at service.

 > **Cost**: Estimated/actual repair cost.

1. Click **Save**.

### Service Stages
* **New**: Requested but not started.

* **Running**: In progress.

* **Completed**: Finished.

* **Cancelled**: Not performed.

Change stages via:

* **Individual service form** (click stage in top-right).

* **Kanban view** (drag and drop).

# 7. Accident Management
### Logging Accidents
1. Go to **Fleet app → Fleet → Services**.

1. Click **New**.

1. Set:

 > **Service Type**: "Accident - Driver's Fault" or "Accident - No Fault".

 > **Description**: Damage details.

 > **Notes**: Accident circumstances.

 > Attach files (police reports, estimates).

1. Click **Save**.

### Accident Reporting
* View total accident costs in **Services dashboard**.

* For detailed cost analysis, go to **Reporting → Costs**.

* Filter by **Vehicle** to see repair expenses.

# 8. Settings
### Contract Alerts
1. Go to **Fleet app → Configuration → Settings**.

1. Set **End Date Contract Alert** (e.g., 30 days before expiry).

1. Responsible persons receive email alerts.

### Vehicle Request Limits (Belgium Only)
1. Set **New Vehicle Request** limit (e.g., 20 vehicles).

1. Employees can request cars only if available vehicles ≤ limit.
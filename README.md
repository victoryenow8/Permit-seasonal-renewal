# Permit Seasonal Renewal

A blockchain-based business licensing platform that manages seasonal permit applications, coordinates site inspections, and regulates outdoor dining through transparent and auditable smart contracts.

## Overview

This system provides a decentralized solution for managing sidewalk cafe permits and other seasonal business licenses, ensuring systematic application processing, thorough site inspections, timely permit issuance, insurance verification, and comprehensive outdoor dining regulation.

## Features

### Seasonal Application Processing
- Submit permit applications for seasonal operations
- Track application status and progress
- Document business details and operating plans
- Manage application fees and payments
- Historical application tracking

### Site Inspection Coordination
- Schedule inspections with city officials
- Document inspection findings and compliance
- Track safety requirements and violations
- Approve or reject based on inspection results
- Re-inspection scheduling and tracking

### Permit Issuance
- Issue approved permits with validity periods
- Generate permit numbers and documentation
- Track permit start and end dates
- Manage permit renewals and extensions
- Digital permit verification

### Insurance Verification
- Verify liability insurance requirements
- Track insurance policy details and expiration
- Ensure coverage meets minimum requirements
- Document insurance updates and changes
- Alert for expiring insurance

### Outdoor Dining Regulation
- Manage sidewalk cafe specifications
- Track seating capacity and dimensions
- Monitor compliance with regulations
- Document violations and enforcement
- Seasonal operation hours tracking

## Smart Contract Architecture

### Core Functions
- `submit-permit-application`: Submit seasonal permit request
- `schedule-inspection`: Coordinate site inspection
- `record-inspection-results`: Document inspection findings
- `verify-insurance`: Validate insurance coverage
- `issue-permit`: Generate approved permit
- `renew-permit`: Process renewal applications
- `record-violation`: Document compliance issues
- `revoke-permit`: Cancel permit if necessary

### Data Structures
- Application records with business details
- Inspection reports with compliance data
- Permit records with validity periods
- Insurance verification records
- Violation tracking and enforcement logs

## Technology Stack

- **Blockchain**: Stacks
- **Smart Contract Language**: Clarity
- **Development Tool**: Clarinet
- **Testing Framework**: Vitest

## Getting Started

### Prerequisites
- Clarinet installed
- Node.js and npm
- Stacks wallet for testing

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd Permit-seasonal-renewal

# Install dependencies
npm install

# Check contract syntax
clarinet check

# Run tests
npm test
```

### Development

```bash
# Create a new contract
clarinet contract new <contract-name>

# Run Clarinet console
clarinet console

# Deploy to testnet
clarinet deploy --testnet
```

## Usage Examples

### Submit Permit Application
```clarity
(contract-call? .sidewalk-cafe-permit-coordinator submit-permit-application 
    business-name 
    location 
    seating-capacity 
    season-dates)
```

### Schedule Inspection
```clarity
(contract-call? .sidewalk-cafe-permit-coordinator schedule-inspection 
    application-id 
    inspector 
    inspection-date)
```

### Issue Permit
```clarity
(contract-call? .sidewalk-cafe-permit-coordinator issue-permit 
    application-id 
    permit-number 
    expiration-date)
```

## Security Considerations

- Official authorization required for inspections
- Multi-level approval process for permits
- Insurance verification mandatory
- Immutable violation records
- Time-stamped audit trails
- Principal-based access control

## Regulatory Compliance

- Municipal code compliance tracking
- ADA accessibility requirements
- Health and safety regulations
- Insurance minimum standards
- Seasonal operation restrictions
- Public right-of-way regulations

## Testing

```bash
# Run all tests
npm test

# Run specific test file
npm test -- sidewalk-cafe-permit-coordinator.test.ts

# Check contract syntax
clarinet check
```

## Project Structure

```
Permit-seasonal-renewal/
├── contracts/
│   └── sidewalk-cafe-permit-coordinator.clar
├── tests/
│   └── sidewalk-cafe-permit-coordinator.test.ts
├── settings/
│   ├── Devnet.toml
│   ├── Testnet.toml
│   └── Mainnet.toml
├── Clarinet.toml
├── package.json
└── README.md
```

## Permit Workflow

1. **Application**: Business submits permit application
2. **Review**: City reviews application for completeness
3. **Inspection**: Inspector conducts site inspection
4. **Insurance**: Verify liability insurance coverage
5. **Approval**: Issue permit if all requirements met
6. **Operation**: Monitor compliance during season
7. **Renewal**: Process renewal for next season

## Inspection Criteria

- Pedestrian clearance requirements
- Seating area dimensions
- Accessibility compliance
- Safety equipment present
- Fire code compliance
- Sanitation standards

## Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## License

MIT License

## Contact

For questions or support, please open an issue in the repository.

## Acknowledgments

Built with Clarinet and the Stacks blockchain ecosystem.

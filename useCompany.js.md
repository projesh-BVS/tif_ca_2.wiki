[Back to Hooks Directory](../wiki/Hooks)

## Overview
The `useCompany.js` file defines a custom React hook called `useCompany`. This hook is used to fetch and manage the state of company data from the backend API using the `swr` library for data fetching and caching.

## Dependencies
- [**swr:**](https://swr.vercel.app/) A React Hooks library for data fetching.
- [**fetcher_Company:**](../wiki/fetcher.js#fetcher_Company) A function from the `fetcher` library used to fetch company data.

## Hook: useCompany

### Purpose
The `useCompany` hook is designed to fetch company data based on a given company ID or URL and manage the state of this data, including loading and error states.

### Parameters
- `id` (string): The ID / URL of the company whose data is to be fetched.
- `isURL` (bool): Flag to read `id` as company ID or URL (Defaults to _false_)

### Returns
An object containing the following properties:
- `company`: The fetched company data.
- `isCompanyLoading`: A boolean indicating whether the data is currently being loaded.
- `isCompanyError`: Any error that occurred while fetching the data.

### Example Usage
```javascript
import useCompany from './useCompany';

const CompanyComponent = ({ companyId }) => {
  const { company, isCompanyLoading, isCompanyError } = useCompany(companyId, false);

  if (isCompanyLoading) return <div>Loading...</div>;
  if (isCompanyError) return <div>Error loading company data</div>;

  return (
    <div>
      <h1>{company.company[0].companyName}</h1>
      <p>{company.company[0].companyAddress}</p>
    </div>
  );
};
```
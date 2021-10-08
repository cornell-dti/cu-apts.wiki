Overview
- 
`src/components/Landlord` holds all components associated with a landlord for use on the landlord's page. The data used to populate the landlord information is retrieved from the Firebase database.

## Component Hierarchy 
```
Landlord
          |
           --- Header
```

### `Header`
- Takes a `landlord`, the number of review, a function to handle a click on a photo, and the average rating as props.
- Renders a header displaying landlord information on the landlord's page. The header is only the top part of the landlord's page, with the rest of the page consisting of reviews for the landlord.
```
type Props = {
  readonly landlord: Landlord;
  readonly numReviews: number;
  readonly handleClick: () => void;
  readonly averageRating: number;
};

export type Landlord = {
  readonly name: string;
  readonly contact: string | null;
  readonly avgRating: number;
  readonly profilePhoto?: string;
  readonly photos: readonly string[]; // can be empty
  readonly reviews: readonly string[]; // array of Review IDs in reviews collection
  readonly properties: readonly string[]; // array of Apartment IDs in apartments collection
  readonly address: string | null;
};
```
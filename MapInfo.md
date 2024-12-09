### MapInfo Component
#### Description
The MapInfo component displays an interactive Google Map showing an apartment's location along with key Cornell University landmarks. It includes walking distance information to major campus locations and provides map controls for zooming and expansion.

#### Props Interface

```typescript
type BaseProps = {
  readonly address: string | null;
  readonly latitude?: number;
  readonly longitude?: number;
  readonly travelTimes?: LocationTravelTimes;
  isMobile: boolean;
};

type MapInfoProps = BaseProps & {
  handleClick: () => void;
  mapToggle: boolean;
};
```


#### Features
- Interactive Google Map centered on apartment location
- Markers for apartment and campus landmarks (Engineering Quad, Ho Plaza, Ag Quad)
- Walking distance information to key campus locations
- Zoom controls and map expansion functionality
- Responsive design with mobile support

#### Example Usage

```typescript
function ApartmentPage() {
return (
  <MapInfo
    address="123 College Ave"
    latitude={42.4445}
    longitude={-76.4836}
    travelTimes={{
      engQuadWalking: 10,
      hoPlazaWalking: 15,
      agQuadWalking: 20
    }}
    handleClick={() => setExpandedMap(true)}
    mapToggle={false}
    isMobile={false}
  />
);
}
```


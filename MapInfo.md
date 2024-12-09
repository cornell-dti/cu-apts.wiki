### MapInfo Component
#### Description
The MapInfo component displays an interactive Google Map showing an apartment's location along with key Cornell University landmarks. It includes walking distance information to major campus locations and provides map controls for zooming and expansion.

#### Props Interface

`typescript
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
};`
> [!important]
> The website currently does not compatible with mobile devices due to screen size limit. Please using tablet, laptop or PC with normal screen size to access the website.


# Basic Structure

The basic layout of all visualization page are handled using `SimulatePageTemplate` in `/src/app/simulate/template.tsx`. This template is a React Component.

```tsx
interface SimulatePageTemplateProps {
  algorithmName?: string;
  snapshots: SimulatorSnapshot[];
  visualizer: VisualizerFuncType;
  cpuStatesComp?: React.ReactNode;
}
```

As the props interface implys, this template component needs following important props:

- `snapshots` as **a list of `SimulatorSnapshot` as the visualization data**.
- `algorithmName` is a string used as a **display name in the Header** of the page.
- `visualizer`: It should be a **React Function Component** or some callable object that will **return a `React.ReactNode`**, which will in charge of **rendering the left part of the template to show custom visualization UI** for specific algorithm and simulator. For example, the visualizer for `MFQSimulator` may render the several feedback queue.

Notice that the template itself doesn’t receive the simulator instance itself. **A simulator must be first configured(if needed) and executed** through `simulate()` to get the final result and the full snapshot list, then pass such list and other info to this SimulatePageTemplate to generate a react page.

# Visualizer Design

A component used as the `visualizer` field of template component should be in pattern with:

```tsx
export type VisualizerFuncType = (props: { snapshots: SimulatorSnapshot[], idx: number }) => React.ReactNode;
```

Which means visualizer component should **receive a single snapshot** and the `idx` of that snapshot in the whole list, then return a `React.ReactNode` as the visualization result.

> Visualizer code lies in the `client.tsx` file in folder of the specific algorithm pages, for example for MFQ: `/src/app/simualte/mfq/client.tsx`.

# Step Control

All step control feature is implemented in the template component. The template component will receive the whole list of snapshot, and it will have the rights to **choose which specific snapshot will be passed** to visualizer component.

We use a state in template to store currently active snapshot index:

```tsx
const [idx, setIdx] = useState(0);
```

And use callback to handle the change:

```tsx
<Space.Compact size="large">
  <Button icon={<AiFillCaretLeft />} onClick={handleIdxChangeGenerator(-1)}>
    Backward
    <Text keyboard>A</Text>
  </Button>
  <Button icon={<AiFillCaretRight />} onClick={handleIdxChangeGenerator(1)}>
    Forward
    <Text keyboard>D</Text>
  </Button>
  <Button icon={<AiOutlineReload />} danger onClick={() => setIdx(0)}>
    Reset
    <Text keyboard>Esc</Text>
  </Button>
</Space.Compact>;
```

_____

The custom callback generator `handleIdxChangeGenerator` will take charge of validating the change of the `idx`:

- `idx` should greater than or equal to zero.
- `idx` should not greater than maximum snapshot index `snapshots.length - 1`

```tsx
function handleIdxChangeGenerator(delta: number) {
  return function (e?: any) {
    let newValue = idx + delta;
    newValue =
      newValue >= props.snapshots.length
        ? props.snapshots.length - 1
        : newValue;
    newValue = newValue < 0 ? 0 : newValue;
    setIdx(newValue);

    try {
      e.preventDefault();
    } catch (e) {}
  };
}
```

> Notice that this function is **NOT directly used as the callback function** to change the value of `idx`, instead, it’s used to **generate a callback function that fit our need** by providing the `delta` value we expected to construct the generated callback function.
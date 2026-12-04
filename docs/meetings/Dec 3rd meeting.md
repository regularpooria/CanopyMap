# Dec 3rd meeting

## Agenda / summary

- Reviewed **three ways of handling graph estimation**: **polynomial**, **piecewise**, and **running average**.
- Planned how to find the perspective **multipliers/dividers**: photograph the *same plant* at different orientations in different pots, knowing the plant's weight. Open to using multiple different plants.
- Next meeting during the break, probably after the New Year's break.
- Discussed Geet's and Andy's notebooks and what they did differently with the ChaiNNer pipeline.

---

## Geet's work

1. She took the ChaiNNer chain file and started translating it into Python. The chain file is a graph of blocks connected to one another that process an image in sequential steps — each step does something to the image, from changing its colours to applying a blur.

   ![ChaiNNer workflow snapshot](../assets/chainner_viewport_snapshot_workflow.png)

2. While turning that workflow into Python, she used AI tools to help create functions. In the workflow we used **Thresholding** to create a mask of the plant; however, when generating it in Python we ended up using a different method called **GrabCut**, which takes an initial HSV seed and refines the mask iteratively.

   The file is in [`look_for_green_in_segments_chain.ipynb`](../../src/tracking/look_for_green_in_segments_chain.ipynb) (the original node graph is [`look_for_green_in_segments_chain.chn`](../../src/tracking/look_for_green_in_segments_chain.chn)).

Some important code blocks to note:

> We blur the image to get rid of texture that can mess with the colours.

```python
def blur_image(bgr: np.ndarray, blur_radius: int = 1) -> np.ndarray:
    """Median blur to reduce sensor/compression noise while keeping edges crisp."""
    if blur_radius <= 0:
        return bgr.copy()
    ksize = 2 * blur_radius + 1
    return cv2.medianBlur(bgr, ksize)
```

> This removes any small specks of green.

```python
def remove_small_specks(mask: np.ndarray, min_area: int = 15) -> np.ndarray:
    """Remove tiny isolated noise specks while keeping main plant and stems."""
    if min_area <= 1:
        return mask
    num_labels, labels, stats, _ = cv2.connectedComponentsWithStats(mask, connectivity=8)
    cleaned = np.zeros_like(mask)
    for i in range(1, num_labels):
        if stats[i, cv2.CC_STAT_AREA] >= min_area:
            cleaned[labels == i] = 255
    return cleaned
```

Results:

![ChaiNNer → Python (GrabCut) results](../assets/chainner_python_grabcut_results.png)

---

## Andy's work

Andy took Geet's work and ran it over the whole dataset to graph plant growth with the improved segmentation algorithm. The work is in [`chainner_tracking_green_pixels_and_graphing.ipynb`](../../src/tracking/chainner_tracking_green_pixels_and_graphing.ipynb).

1. He improved Geet's work by overlaying the **SAM** segmentation zone to get rid of other plants seeping into the frame from the sides, which the green-mask algorithm would also select. Merging the two different masks and taking the **intersection** of the two gives this:

   ![SAM ∩ green-mask intersection results](../assets/chainner_sam_green_intersection.png)

2. Andy also used **multiprocessing** to speed up Geet's code, since it would otherwise take hours to compute.

   ![Growth tracking plot](../assets/chainner_growth_tracking_plot.png)

---

## Conclusion

Looking at the graph, we realized that we really need to find **multipliers and dividers** for plants that are closer to and farther from the camera, to normalize our results. To do this, we came up with a plan: we're going to reach out to our supervisor to go to the farm and start taking pictures of 2–3 different plants whose weight we know, in different pots and different orientations. Since the weight is the same across all of our pictures, we can run our algorithm on them and see how the perceived numbers look, then determine what factors, on average, we have to apply to them to make them all match (in other words, normalize our numbers based on which pot and location they are from).

We are going to meet again during the winter break, and we'll set up our farm visit soon to take care of this experiment.

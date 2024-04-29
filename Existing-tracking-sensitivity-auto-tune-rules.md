## Existing rules

1. Wait for a day/night determination before we do anything
2. Lower sensitivity immediately if max blobs reached
3. Increase sensitivity past medium only during the day, if set to high and its night, lower to medium. If we have a star mask enabled then night sensitivity can be set to high or high_c as well.
4. Lower sensitivity immediately if we have bimodal cloud cover and cloud cover is between 10% and 90%
5. Increase sensitivity after a number of iterations, currently set to 5

## Ideas for Future

Auto tune 
- Could make use of the Cloud velocity map from HSV color space
  - Why? Low broken fast moving cloud is problematic. But high broken slow cloud is not. So switching sensitivity based on bimodal solely can be overly cautious
  - We could look at building cloud velocity into the rule set for setting the sensitivity
- Could make use of frame regional brightness / luminosity to identify likely sun or moon position
  - We can have sun breaking through in what it still determines as 100% cloud cover conditions (i.e. a transition from cloudy to broken).  If sun is shining through this can cause detections we don’t want while auto tune is probably set to high sensitivity.
  - Sometimes very thin cloud is estimated as 100% cover. If sun is shining through this can cause false positives.

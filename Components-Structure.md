# Components Structure Overview

### <pomo-timer>
- **shadow**
    - **style**: type `style`
    - **wrapper**: type `span`, class `wrapper`
        - **currentMode**: type `p`, class: `mode`
        - **progressContainer**: type `div`, class `progress-container`
            - **progressTopSection**: type `div`, class `progress-top-section`, style: `flex, row`
            - **progressBottomSection**: type `div`, class `progress-bottom-section`, style: `flex, row`
                - **square**: type `p`, class `square`, id `square#`
                - **space** type `p`, class `space`
        - **timerText**: type `h1`, class `time`, id `timer-text`
        - **timerButton**: type `button`

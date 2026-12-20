# v2

![MOE Agent](moe-256.png)

## SVG

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1024 1024" width="1024" height="1024">
  <rect x="0" y="0" width="1024" height="1024" fill="#F7FBFF" />
  <defs>
    <linearGradient id="blend">
      <stop stop-color="#00D8BF" />
      <stop offset="1" stop-color="#4940FC" />
    </linearGradient>
    <linearGradient id="space" gradientUnits="userSpaceOnUse" x1="300" y1="250" x2="715" y2="725">
      <stop stop-color="#00D8BF" />
      <stop offset="1" stop-color="#4940FC" />
    </linearGradient>
  </defs>
  <g id="logo" stroke="url(#space)" fill="none" stroke-width="25" stroke-linecap="round" stroke-linejoin="round">
    <clipPath id="outside">
      <path clip-rule="evenodd" d="M0 0H1024V1024H0Z M248 390 L775 390 Q778 452 767 511 C790 560 799 595 799 625 C799 659 786 695 765 725 C645 883 378 883 258 725 C216 669 214 586 256 514 Q246 450 248 390Z" />
    </clipPath>
    <g clip-path="url(#outside)">
      <path id="rear" transform="translate(512 659) rotate(-16)" stroke="url(#blend)" stroke-width="10" d="M-490 0 A490 155 0 0 1 490 0 M-410 0 A410 111 0 0 1 410 0" />
    </g>
    <path id="chin" d="M258 725 C276 748.700 297.308 768.845 320.930 785.435" />
    <path id="outline" d="M258 725 C216 669 214 586 256 514 C241 429 247 331 271 293 C294 257 374 318 414 370 C438 401 421 432 390 449 C351 469 327 439 350 413 C389 369 501 343 601 374 C644 324 729 256 753 293 C778 333 782 425 767 511 C761 539 744 555 719 559 C654 571 567 489 524 407 C468 299 506 206 584 201" />
    <clipPath id="cheek-limit">
      <rect width="1024" height="666" />
    </clipPath>
    <path clip-path="url(#cheek-limit)" id="right-cheek" d="M708 437 C760 481 797 556 799 625 C799 659 786 695 765 725" />
    <g id="whiskers" stroke="#4544CA" stroke-width="13">
      <path d="M365 614L305 600 M365 644L305 658" />
      <path d="M659 614L719 600 M659 644L719 658" />
    </g>
    <path id="canine" stroke="#4544CA" stroke-width="9" d="M547.627 650.845 Q554 668 566 675 Q576 665 581.54 644.249" />
    <path id="mouth" stroke="#4544CA" stroke-width="16" d="M432 614 C422 655 480 660 512 639 C544 660 602 655 592 614" />
    <g transform="translate(512 659) rotate(-16)" stroke-linecap="butt">
      <path stroke="#F7FBFF" stroke-width="43" d="M490 0 A490 155 0 0 1 -490 0 M410 0 A410 111 0 0 1 -410 0" />
      <path id="front" stroke-linecap="round" stroke="url(#blend)" stroke-width="10" d="M490 0 A490 155 0 0 1 -490 0 M410 0 A410 111 0 0 1 -410 0" />
    </g>
    <g id="planets" fill="#FF755D" stroke="#F7FBFF" stroke-width="10">
      <circle cx="584" cy="201" r="30" />
      <circle cx="675" cy="412" r="26" />
    </g>
  </g>
</svg>
```

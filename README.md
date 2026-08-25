// ==UserScript==
// @name         Pemutaran Audio & Video Latar Belakang
// @namespace    http://tampermonkey.net/
// @version      1.3
// @description  Mengizinkan audio dan video diputar dilatar belakang.
// @author       You
// @match        *://*/*
// @grant        none
// @run-at       document-start
// ==/UserScript==

(function() {
    'use strict';

    // 1. blocking something 
    Object.defineProperty(document, 'hidden', {value: false, writable: false});
    Object.defineProperty(document, 'visibilityState', {value: 'visible', writable: false});

    const blockEvent = (event) => {
        event.stopImmediatePropagation();
    };

    window.addEventListener('visibilitychange', blockEvent, true);
    window.addEventListener('webkitvisibilitychange', blockEvent, true);
    window.addEventListener('pagehide', blockEvent, true);
    window.addEventListener('blur', blockEvent, true);

    // 2. avoiding video to pause
    document.addEventListener('pause', (event) => {
        const target = event.target;
        
        // confirm video tag
        if (target && target.tagName === 'VIDEO') {
            // logic for device
            if (!document.hasFocus()) {
                // give less delay
                setTimeout(() => {
                    target.play().catch(err => console.log('Gagal auto-play:', err));
                }, 50);
            }
        }
    }, true);
})();

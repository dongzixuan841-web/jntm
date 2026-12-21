(function () {
  "use strict";
  if (document.getElementById("floating-pet-widget")) return;

  var style = document.createElement("style");
  style.textContent = [
    "#floating-pet-widget{position:fixed;z-index:90;right:22px;bottom:22px;width:96px;height:96px;cursor:grab;touch-action:none;user-select:none;filter:drop-shadow(0 9px 8px rgba(42,77,37,.2))}",
    "#floating-pet-widget:active{cursor:grabbing}",
    "#floating-pet-widget svg{display:block;width:96px;height:96px;overflow:visible;animation:fpet-breathe 3.2s ease-in-out infinite}",
    "#floating-pet-widget.is-jump svg{animation:fpet-jump .48s ease}",
    "#floating-pet-widget .fpet-eye{transform-origin:center;animation:fpet-blink 5s infinite}",
    "#floating-pet-widget .fpet-wing{transform-origin:29px 72px;animation:fpet-wing 5.5s infinite}",
    "#fpet-bubble{position:absolute;right:66px;bottom:88px;width:max-content;max-width:210px;padding:9px 12px;border:1px solid var(--line,#e2e8e5);border-radius:14px 14px 4px 14px;color:var(--text,#1f2937);background:var(--card,#fff);box-shadow:0 8px 24px rgba(20,65,43,.13);font:13px/1.5 'PingFang SC','Microsoft YaHei',sans-serif;pointer-events:none}",
    "#floating-pet-widget .fpet-heart{position:absolute;left:42px;top:12px;color:#fb7185;font-size:20px;pointer-events:none;animation:fpet-heart .9s ease-out forwards}",
    "@keyframes fpet-breathe{50%{transform:scale(1.025,.975)}}",
    "@keyframes fpet-blink{0%,46%,50%,100%{transform:scaleY(1)}48%{transform:scaleY(.08)}}",
    "@keyframes fpet-wing{0%,70%,100%{transform:rotate(0)}76%,84%{transform:rotate(-22deg)}80%,88%{transform:rotate(6deg)}}",
    "@keyframes fpet-jump{45%{transform:translateY(-22px) scale(1.04,.96)}}",
    "@keyframes fpet-heart{to{transform:translate(10px,-42px) scale(1.3);opacity:0}}",
    "@media(max-width:720px){#floating-pet-widget{right:12px;bottom:76px;width:82px;height:82px}#floating-pet-widget svg{width:82px;height:82px}#fpet-bubble{right:55px;bottom:76px}}",
    "@media(prefers-reduced-motion:reduce){#floating-pet-widget *{animation-duration:.01ms!important;animation-iteration-count:1!important}}"
  ].join("");
  document.head.appendChild(style);

  var pet = document.createElement("div");
  pet.id = "floating-pet-widget";
  pet.setAttribute("aria-label", "桌面宠物小鸡");
  pet.innerHTML = '<div id="fpet-bubble" hidden></div><svg viewBox="0 0 120 120" aria-hidden="true"><ellipse cx="60" cy="108" rx="31" ry="6" fill="rgba(83,86,28,.15)"/><path d="M52 31c-7-10-2-17 3-8 1-13 8-15 6-3 6-10 11-4 4 6" fill="#FFE477" stroke="#E2A930" stroke-width="2"/><path d="M60 27c-27 0-43 18-43 43 0 23 17 36 43 36s43-13 43-36c0-25-16-43-43-43Z" fill="#FFE477" stroke="#E8B43D" stroke-width="2.2"/><ellipse class="fpet-wing" cx="29" cy="72" rx="9" ry="17" fill="#FFDA55" stroke="#E8B43D" stroke-width="2"/><ellipse cx="91" cy="72" rx="9" ry="17" fill="#FFDA55" stroke="#E8B43D" stroke-width="2"/><g class="fpet-eye"><circle cx="45" cy="61" r="6" fill="#2D2A23"/><circle cx="75" cy="61" r="6" fill="#2D2A23"/><circle cx="43" cy="59" r="2" fill="#fff"/><circle cx="73" cy="59" r="2" fill="#fff"/></g><ellipse cx="35" cy="73" rx="7" ry="4" fill="#F7AAA2" opacity=".65"/><ellipse cx="85" cy="73" rx="7" ry="4" fill="#F7AAA2" opacity=".65"/><path d="m54 69 6 5 6-5-6-2Z" fill="#F59E2D"/><path d="M46 103v7m0 0h-9m9 0h9M74 103v7m0 0h-9m9 0h9" stroke="#F59E2D" stroke-width="4" stroke-linecap="round"/></svg>';
  document.body.appendChild(pet);

  var bubble = document.getElementById("fpet-bubble");
  var lines = ["叽叽！今天也要加油哦！", "今天的单词记住了吗？", "跟我一起学日语吧！", "がんばって！", "学习辛苦啦！"];
  var hideTimer = null;

  function say(text) {
    clearTimeout(hideTimer);
    bubble.textContent = text;
    bubble.hidden = false;
    hideTimer = setTimeout(function () { bubble.hidden = true; }, 2600);
  }

  var dragging = false, moved = false, startX = 0, startY = 0, originLeft = 0, originTop = 0;
  pet.addEventListener("pointerdown", function (event) {
    dragging = true; moved = false; startX = event.clientX; startY = event.clientY;
    var rect = pet.getBoundingClientRect(); originLeft = rect.left; originTop = rect.top;
    pet.setPointerCapture(event.pointerId);
  });
  pet.addEventListener("pointermove", function (event) {
    if (!dragging) return;
    var dx = event.clientX - startX, dy = event.clientY - startY;
    if (Math.abs(dx) + Math.abs(dy) > 4) moved = true;
    if (!moved) return;
    var left = Math.max(6, Math.min(window.innerWidth - pet.offsetWidth - 6, originLeft + dx));
    var top = Math.max(72, Math.min(window.innerHeight - pet.offsetHeight - 6, originTop + dy));
    pet.style.left = left + "px"; pet.style.top = top + "px"; pet.style.right = "auto"; pet.style.bottom = "auto";
  });
  pet.addEventListener("pointerup", function () {
    dragging = false;
    if (moved) return;
    pet.classList.remove("is-jump"); void pet.offsetWidth; pet.classList.add("is-jump");
    var heart = document.createElement("span"); heart.className = "fpet-heart"; heart.textContent = "♥"; pet.appendChild(heart);
    setTimeout(function () { heart.remove(); }, 900);
    say(lines[Math.floor(Math.random() * lines.length)]);
    setTimeout(function () { pet.classList.remove("is-jump"); }, 500);
  });
  pet.addEventListener("pointercancel", function () { dragging = false; });
  setTimeout(function () { say("叽叽！今天也要加油哦！"); }, 800);
})();
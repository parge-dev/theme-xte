//!wrt $BSPEC:{"icn":"misc/theme","cpr":"Copyright (c) XTEct 2026.","dsc":"Theme and DWP Manager","frn":"Theme XTE Lite","aut":"XTEct","ver":1,"ssy":"gui"}

return await (async () => {
  const xteAppDir = "C:/user/desktop/dev/apps/theme xte lite";
  const xteThemesDir = `${xteAppDir}/themes`;
  const xteDwpDir = `${xteAppDir}/dwp`;

  class ThemeXTELiteApp extends WApplication {
    constructor() {
      super();
    }

    async main(argv) {
      super.main(argv);

      const win = this.createWindow({
        title: "Theme XTE Lite - by XTEct",
        width: 360,
        height: 350,
        resizable: false,
        center: true
      });

      const rootEl = win.wndObject || win.element || win.body;
      const body = (rootEl && rootEl.querySelector)
        ? (rootEl.querySelector(".content, .window-body, .w96-window-body") || rootEl)
        : rootEl;

      body.style.padding = "12px";
      body.style.display = "flex";
      body.style.flexDirection = "column";
      body.style.gap = "8px";
      body.style.boxSizing = "border-box";

      const header = document.createElement("div");
      header.innerHTML = "<b>Theme XTE Lite</b><br><small>Click an item below to select it</small>";
      body.appendChild(header);

      let selectedTheme = "";
      let selectedDwp = "";

      // Helper to build a reliable clickable list box
      const createListBox = (onSelect) => {
        const box = document.createElement("div");
        box.style.height = "68px";
        box.style.overflowY = "auto";
        box.style.background = "#ffffff";
        box.style.color = "#000000";
        box.style.border = "2px inset #808080";
        box.style.padding = "2px";
        box.style.userSelect = "none";

        box.setItems = (items) => {
          box.innerHTML = "";
          items.forEach((item, idx) => {
            const row = document.createElement("div");
            row.textContent = item.label;
            row.style.padding = "3px 6px";
            row.style.cursor = "pointer";
            row.style.fontSize = "12px";

            const selectRow = () => {
              Array.from(box.children).forEach(c => {
                c.style.background = "transparent";
                c.style.color = "#000000";
              });
              row.style.background = "#800000";
              row.style.color = "#ffffff";
              onSelect(item.value);
            };

            row.onmousedown = (e) => {
              e.stopPropagation();
              selectRow();
            };

            box.appendChild(row);
            if (idx === 0) selectRow();
          });
        };

        return box;
      };

      // --- CSS THEME SECTION ---
      const themeLabel = document.createElement("label");
      themeLabel.textContent = "CSS Themes (themes/):";
      body.appendChild(themeLabel);

      const themeList = createListBox((val) => { selectedTheme = val; });
      body.appendChild(themeList);

      const themeBtnRow = document.createElement("div");
      themeBtnRow.style.display = "flex";
      themeBtnRow.style.gap = "6px";

      const applyThemeBtn = document.createElement("button");
      applyThemeBtn.textContent = "Apply & Install Theme";
      applyThemeBtn.style.flex = "1";
      applyThemeBtn.style.padding = "5px";

      const resetThemeBtn = document.createElement("button");
      resetThemeBtn.textContent = "Reset Default";
      resetThemeBtn.style.padding = "5px";

      themeBtnRow.appendChild(applyThemeBtn);
      themeBtnRow.appendChild(resetThemeBtn);
      body.appendChild(themeBtnRow);

      // --- DWP WALLPAPER SECTION ---
      const dwpLabel = document.createElement("label");
      dwpLabel.textContent = "Animated Wallpapers (dwp/):";
      dwpLabel.style.marginTop = "4px";
      body.appendChild(dwpLabel);

      const dwpList = createListBox((val) => { selectedDwp = val; });
      body.appendChild(dwpList);

      const applyDwpBtn = document.createElement("button");
      applyDwpBtn.textContent = "Install & Open Wallpaper Picker";
      applyDwpBtn.style.padding = "5px";
      body.appendChild(applyDwpBtn);

      // --- STATUS BAR ---
      const statusText = document.createElement("div");
      statusText.style.fontSize = "11px";
      statusText.style.marginTop = "2px";
      statusText.textContent = "Status: Ready";
      body.appendChild(statusText);

      // Load items from folders
      try {
        const themes = await w96.FS.readdir(xteThemesDir);
        const cssItems = themes
          .filter(p => p.endsWith(".css"))
          .map(p => ({ label: p.split("/").pop(), value: p }));
        themeList.setItems(cssItems);
      } catch {
        statusText.textContent = "Error reading themes folder";
      }

      try {
        const dwps = await w96.FS.readdir(xteDwpDir);
        const dwpItems = dwps
          .filter(p => p.endsWith(".dwp"))
          .map(p => ({ label: p.split("/").pop(), value: p }));
        dwpList.setItems(dwpItems);
      } catch {
        statusText.textContent = "Error reading dwp folder";
      }

      // Apply Theme Handler
      applyThemeBtn.onmousedown = async (e) => {
        e.stopPropagation();
        if (!selectedTheme) return;
        try {
          const css = await w96.FS.readstr(selectedTheme);
          try { await w96.FS.unlink("C:/system/boot/red.css"); } catch {}
          try { await w96.FS.unlink("C:/system/boot/xte-active.css"); } catch {}

          await w96.FS.writestr("C:/system/boot/xte-active.css", css);

          let liveTag = document.getElementById("xte-live-theme");
          if (!liveTag) {
            liveTag = document.createElement("style");
            liveTag.id = "xte-live-theme";
            document.head.appendChild(liveTag);
          }
          liveTag.textContent = css;

          statusText.textContent = `Applied & installed: ${selectedTheme.split("/").pop()}`;
        } catch (err) {
          statusText.textContent = "Failed: " + err.message;
        }
      };

      // Reset Default Handler
      resetThemeBtn.onmousedown = async (e) => {
        e.stopPropagation();
        try { await w96.FS.unlink("C:/system/boot/red.css"); } catch {}
        try { await w96.FS.unlink("C:/system/boot/xte-active.css"); } catch {}
        const liveTag = document.getElementById("xte-live-theme");
        if (liveTag) liveTag.remove();
        statusText.textContent = "Reset to default! Reboot to clear old styles.";
      };

      // Install DWP Handler
      applyDwpBtn.onmousedown = async (e) => {
        e.stopPropagation();
        if (!selectedDwp) return;
        try {
          const fileName = selectedDwp.split("/").pop();
          const content = await w96.FS.readstr(selectedDwp);
          await w96.FS.writestr(`C:/system/wallpapers/dynamic/${fileName}`, content);
          statusText.textContent = `Installed ${fileName} -> Opening dynwp-prefs...`;
          w96.sys.execCmd("dynwp-prefs");
        } catch (err) {
          statusText.textContent = "Failed: " + err.message;
        }
      };

      win.show();
    }
  }

  return await WApplication.execAsync(new ThemeXTELiteApp(), this.boxedEnv.args, this);
})();

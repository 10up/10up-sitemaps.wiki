### **Plugin Activation**
Ensure the seamless installation and activation of the 10up-sitemap.

### **Test Steps**
Install the 10up-sitemap plugin from the WordPress repository.
Activate the plugin.
Verify that there are no activation errors or conflicts with other plugins

### **Expected Result:**
No activation errors or conflicts with other plugins should be displayed.

---
### **Sitemaps Generate**
- By using the WP-CLI command, verify that a user can generate a site map.
- WP-CLI should be installed in the system.

### **Test Steps**
1. Activate the plugin
2. Open Terminal
3. Run the WP-CLI command: wp tenup-sitemaps generate

### **Expected Result:**
Sitemaps should be generated and displayed in the terminal

---
### **Generate sitemap with range**
Verify the --range option can be used to only index information within a specified age range.

### **Test Steps**
1. Activate the plugin
2. Open Terminal
3. Run the WP-CLI command: sitemaps generate --range=12

### **Expected Result:**
This would create a sitemap that indexes content created/updated within the last 12 months

---
### **Public Posts indexes**
Verify that It indexes all public posts, post type archives, and taxonomy term archives. Images are parsed and included in posts.

### **Test Steps**
1. Activate the plugin
2. Open Terminal
3. Run the WP-CLI command: wp tenup-sitemaps generate

### **Expected Result:**
All public posts, post type archives, and taxonomy term archives. Images are parsed and included in posts.

---
### **Translated content**
Translated content needs to be manually filtered in via tenup_sitemaps_term_translations.

### **Test Steps**
1. Activate the plugin
2. Open Terminal
3. Run the WP-CLI command: wp tenup_sitemaps_term_translations generate

### **Expected Result:**
Translated content should be manually filtered when you run the command.

---
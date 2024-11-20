To add a new user named `dor` and grant them `sudo` privileges on Ubuntu, follow these steps:

1. **Create the New User:**

   Open the terminal and run the following command to add a new user called `dor`. You'll be prompted to set a password and provide some additional information (which you can skip by pressing Enter).

   ```bash
   sudo adduser dor
   ```

2. **Add the User to the `sudo` Group:**

   To grant `dor` the ability to run commands with `sudo`, add them to the `sudo` group using the following command:

   ```bash
   sudo usermod -aG sudo dor
   ```

   - The `-aG` option appends the user to the specified group(s).

3. **Verify the User's `sudo` Access (Optional):**

   Switch to the new user account:

   ```bash
   su - dor
   ```

   Test a command with `sudo`:

   ```bash
   sudo whoami
   ```

   - You should be prompted for `dor`'s password. After entering it, the command should output `root`, indicating `sudo` access is granted.

**Notes:**

- **Groups and Permissions:** In Ubuntu, users in the `sudo` group are granted administrative privileges.
- **Avoid Editing `/etc/sudoers` Directly:** Modifying the `/etc/sudoers` file can be risky and may lead to system misconfigurations. Using the `usermod` command is safer and more straightforward.
- **Removing `sudo` Access:** If you ever need to revoke `sudo` privileges from `dor`, you can remove them from the `sudo` group:

  ```bash
  sudo deluser dor sudo
  ```

**Summary:**

- **Add User:** `sudo adduser dor`
- **Grant `sudo` Access:** `sudo usermod -aG sudo dor`

By following these steps, `dor` will have a new user account with the ability to execute commands using `sudo`.
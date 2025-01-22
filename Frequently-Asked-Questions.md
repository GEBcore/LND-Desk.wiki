## Address Generation & Usage
**Q: Why do I get a different address for each transaction? Is this normal?**

A: For each LND transaction, a new address will be generated, which will cause your funds to be scattered across multiple addresses. However, when using BEVM Hub, it will maintain the same address for you consistently. Please make sure to use it in conjunction with BEVM Hub. 

## LND Node Backup
**Q: How should I backup my LND node?**

A: You need to backup your entire LND node folder. Therefore, we recommend that you do not delete your node folder. In the future, we will provide a one-click backup service.

*Important: Always maintain a secure backup of your node folder to prevent data loss.*

## Managing Multiple Wallets
**Q: What should I be aware of when switching between wallets?**

A: If you want to interact with multiple wallets, please change your node folder on the homepage. It's important to clarify that when running multiple nodes, you must pay attention to port occupation issues. It is not recommended to run multiple nodes simultaneously.

*Warning: Running multiple nodes at the same time may cause port conflicts and other technical issues.*

## MacOS error: "Lnd Config Error"
Choose your Lnd Directory again
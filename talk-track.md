# Talk track: AZ-104, Microsoft Azure Administrator

_Every line in **bold** is what you say aloud. Lines that start with Show:, Do: or Note: are directions for you._
_Delivery: Thursday 3 December 2026. The persona and company are fictitious._

## Open with the storyline (about 3 minutes)

Show: index.html, the persona at the top.

**Meet Ravi, network administrator at Contoso.**

**In Ravi's words: “Two new networks this week, and the factory adds devices every month. How do I keep it tidy?”**

**Plan the network once. Reuse it everywhere.**

Show: beat 09:00, Plan.

**At 09:00, plan: Lay out the core network with room to grow.**

**The result: SharedServicesSubnet (10.20.10.0/24) and DatabaseSubnet (10.20.20.0/24) are listed.**

Show: beat 09:20, Reuse.

**At 09:20, reuse: Turn the design into a template for the factory network.**

**The result: SensorSubnet1 (10.30.20.0/24) and SensorSubnet2 (10.30.21.0/24) are listed.**

Show: beat 09:40, Protect.

**At 09:40, protect: Let web traffic in and keep the subnet off the internet.**

**The result: AllowASG allows TCP 80,443 from asg-web at priority 100.**

Show: beat 10:00, Name.

**At 10:00, name: Give the public zone a name people can resolve.**

**The result: www.contosoxyz104.com (or your own zone name) resolves to 10.1.1.4.**

Show: beat 10:15, Hide.

**At 10:15, hide: Keep sensor names private to the factory network.**

**The result: No name server records are listed: that's expected for a private zone.**

Show: the before-and-after table.

**These timings are illustrative, not measured. Watch where the time goes.**

## Lab 04: Implement virtual networking (50 minutes)

Show: lab-04-implement-virtual-networking.html, Presenter walkthrough. Press F for full screen; → or Space moves on.

**Region and cost: the steps use East US. There's no charge for Azure Virtual Network itself; other resources can be billed in your own subscription, so delete the resource group when you finish (Microsoft Learn).**

### Exercise 1: Create a virtual network with subnets in the portal (12 min)

Do: Section › Exercise 1, then step through.

**Create CoreServicesVnet (10.20.0.0/16) with two /24 subnets, then export it as a template for exercise 2.**

**Why it matters: A virtual network is your own private network in Azure. Planning a large address space and separate subnets now leaves room to grow and keeps workloads apart; avoid overlapping ranges so networks can connect later.**

**How you know it worked: SharedServicesSubnet (10.20.10.0/24) and DatabaseSubnet (10.20.20.0/24) are listed.**

**How you know it worked: 251 usable addresses in each /24 subnet.**

**Here's how to work it out: A /24 subnet has 256 addresses. Azure reserves 5 in every subnet, so 256 − 5 = 251.**

**Watch out: Every subnet loses five addresses that Azure reserves, so size subnets with that in mind.**

Note: https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview

### Exercise 2: Create a virtual network from a template (12 min)

Do: Section › Exercise 2, then step through.

**Edit the exported template to describe ManufacturingVnet (10.30.0.0/16), then deploy it with Deploy a custom template.**

**Why it matters: A template describes the network as code, so you can deploy the same design again with new names and ranges instead of repeating every click. For changes to existing deployments, a what-if preview shows what would change without changing anything.**

**Notice the real control here: Review + create validates the deployment and shows every value before anything is created. For template changes you can also run a what-if preview, which doesn't change any resources.**

**How you know it worked: SensorSubnet1 (10.30.20.0/24) and SensorSubnet2 (10.30.21.0/24) are listed.**

**Watch out: If a deployment fails part way and you deploy again, remove the resources that were already created, then retry.**

Note: https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/deploy-what-if

### Exercise 3: Control traffic with an application security group and a network security group (14 min)

Do: Section › Exercise 3, then step through.

**Create asg-web and myNSGSecure, associate the NSG with SharedServicesSubnet, allow web traffic from the ASG and deny outbound internet traffic.**

**Why it matters: A network security group allows or denies traffic with rules processed in priority order, lower numbers first. An application security group lets a rule target a group of servers by role instead of by IP address, so the policy keeps working as servers change.**

**How you know it worked: AllowASG allows TCP 80,443 from asg-web at priority 100.**

**How you know it worked: AllowInternetOutBound is listed at priority 65001 and can't be deleted: that's expected.**

**How you know it worked: DenyInternetOutbound (4096) is processed before AllowInternetOutBound (65001), so outbound internet traffic is denied.**

**Here's how to work it out: Rules are processed in priority order, lower numbers first, and 4096 is the highest number a rule you create can use.**

Note: https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview

### Exercise 4: Configure public and private Azure DNS zones (12 min)

Do: Section › Exercise 4, then step through.

**Create a public DNS zone with a www record and test it with nslookup, then create the private zone private.contoso.com, link it to ManufacturingVnet and add a sensorvm record.**

**Why it matters: Azure DNS hosts both internet-facing domains and private zones. A private zone resolves names only for the virtual networks linked to it, so internal names such as sensors stay off the internet.**

**How you know it worked: www.contosoxyz104.com (or your own zone name) resolves to 10.1.1.4.**

**How you know it worked: No name server records are listed: that's expected for a private zone.**

**Watch out: contoso.com is reserved: pick a unique zone name and use that same name in nslookup.**

Note: https://learn.microsoft.com/en-us/azure/dns/dns-overview

### Clean-up

**If you used your own subscription, select the az104-rg4 resource group › Delete resource group, enter the name and select Delete.**

**Or run az group delete --name az104-rg4 in Cloud Shell.**

### Your turn

**Add a third subnet, SensorSubnet3 (10.30.22.0/24), to the template and redeploy it.**

**Add an api record (10.1.1.5) to the private zone. Which network can resolve it?**

## Close

**Plan the network once. Reuse it everywhere.**

**This walkthrough was created with AI assistance from the lab instructions and Microsoft Learn, and I reviewed it.**

**The screens are simplified recreations, so always follow the real lab and the real product.**

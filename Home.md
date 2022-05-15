// Import the filesystem module
const fs = require("fs");

let directory_name = "results/2022-05-15T06.37.31.799Z";

// Function to get current filenames
// in directory
let filenames = fs.readdirSync(directory_name);
let a=[];
console.log("\nFilenames in directory:");
filenames.forEach((file) => {
    console.log("File:", file);
});

${config.browsers.map(b=>browser(b, resInfo[b]))}
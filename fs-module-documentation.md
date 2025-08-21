# Node.js fs Module Documentation
## Roman Urdu mein File System Module ki Complete Guide

---

## Table of Contents
1. [Introduction](#introduction)
2. [Basic Methods](#basic-methods)
3. [Reading Files](#reading-files)
4. [Writing Files](#writing-files)
5. [Directory Operations](#directory-operations)
6. [File Stats](#file-stats)
7. [Async vs Sync](#async-vs-sync)
8. [Promises API](#promises-api)
9. [Interview Questions](#interview-questions)

---

## Introduction

**fs module kya hai?**
Node.js ka fs (File System) module aap ko file system ke saath interact karne ki facility deta hai. Iske through aap files ko read, write, create, delete kar sakte hain.

```javascript
// fs module ko import karna
const fs = require('fs');

// Promise-based API ke liye
const fsPromises = require('fs').promises;
// Ya phir
const fs = require('fs/promises');
```

---

## Basic Methods

### 1. fs.readFile() - File Padhna

**Explanation (Roman Urdu):** Ye method kisi file ko asynchronously read karta hai.

```javascript
const fs = require('fs');

// Callback style
fs.readFile('example.txt', 'utf8', (err, data) => {
    if (err) {
        console.error('Error aya hai:', err);
        return;
    }
    console.log('File ka content:', data);
});

// Binary data ke liye
fs.readFile('image.png', (err, data) => {
    if (err) throw err;
    console.log('File ka size:', data.length, 'bytes');
});
```

### 2. fs.readFileSync() - Synchronous File Reading

**Explanation:** Ye method file ko synchronously read karta hai, matlab code yahan rok kar wait karega.

```javascript
const fs = require('fs');

try {
    const data = fs.readFileSync('example.txt', 'utf8');
    console.log('File content:', data);
} catch (err) {
    console.error('Error:', err.message);
}
```

---

## Writing Files

### 1. fs.writeFile() - File Likhna

**Explanation:** Naye file banane ya existing file ko overwrite karne ke liye use hota hai.

```javascript
const fs = require('fs');

const content = 'Ye mera naya content hai!';

fs.writeFile('newfile.txt', content, 'utf8', (err) => {
    if (err) {
        console.error('Write karte waqt error:', err);
        return;
    }
    console.log('File successfully save ho gayi!');
});

// JSON data write karna
const jsonData = { name: 'Ahmad', age: 25, city: 'Karachi' };
fs.writeFile('data.json', JSON.stringify(jsonData, null, 2), (err) => {
    if (err) throw err;
    console.log('JSON file save ho gayi!');
});
```

### 2. fs.appendFile() - File mein Add karna

**Explanation:** Existing file ke end mein content add karne ke liye.

```javascript
const fs = require('fs');

fs.appendFile('log.txt', '\nNaya log entry: ' + new Date(), (err) => {
    if (err) throw err;
    console.log('Content append ho gaya!');
});
```

### 3. fs.writeFileSync() - Synchronous Writing

```javascript
const fs = require('fs');

try {
    fs.writeFileSync('sync-file.txt', 'Synchronous content');
    console.log('File synchronously write ho gayi!');
} catch (err) {
    console.error('Error:', err);
}
```

---

## Directory Operations

### 1. fs.mkdir() - Directory Banana

**Explanation:** Naye folder banane ke liye.

```javascript
const fs = require('fs');
const path = require('path');

// Single directory
fs.mkdir('new-folder', (err) => {
    if (err) {
        console.error('Folder banane mein error:', err);
        return;
    }
    console.log('Folder ban gaya!');
});

// Nested directories with recursive option
fs.mkdir('parent/child/grandchild', { recursive: true }, (err) => {
    if (err) throw err;
    console.log('Nested folders ban gaye!');
});
```

### 2. fs.readdir() - Directory Contents Padhna

**Explanation:** Folder ke andar kya files/folders hain wo dekhne ke liye.

```javascript
const fs = require('fs');

fs.readdir('.', (err, files) => {
    if (err) {
        console.error('Directory read karne mein error:', err);
        return;
    }
    
    console.log('Current directory mein ye files hain:');
    files.forEach(file => {
        console.log('- ' + file);
    });
});

// With file types
fs.readdir('.', { withFileTypes: true }, (err, dirents) => {
    if (err) throw err;
    
    dirents.forEach(dirent => {
        const type = dirent.isDirectory() ? '[DIR]' : '[FILE]';
        console.log(type, dirent.name);
    });
});
```

### 3. fs.rmdir() - Directory Delete karna

```javascript
const fs = require('fs');

// Empty directory delete karna
fs.rmdir('empty-folder', (err) => {
    if (err) {
        console.error('Folder delete karne mein error:', err);
        return;
    }
    console.log('Folder delete ho gaya!');
});

// Non-empty directory (Node.js 12+)
fs.rmdir('folder-with-files', { recursive: true }, (err) => {
    if (err) throw err;
    console.log('Folder aur uski saari files delete ho gayin!');
});
```

---

## File Stats

### fs.stat() - File Information

**Explanation:** File ke bare mein detailed information lene ke liye.

```javascript
const fs = require('fs');

fs.stat('example.txt', (err, stats) => {
    if (err) {
        console.error('Stat check karne mein error:', err);
        return;
    }
    
    console.log('File Stats:');
    console.log('- Size:', stats.size, 'bytes');
    console.log('- Created:', stats.birthtime);
    console.log('- Modified:', stats.mtime);
    console.log('- Is Directory:', stats.isDirectory());
    console.log('- Is File:', stats.isFile());
});

// File exists check karna (deprecated method)
fs.access('somefile.txt', fs.constants.F_OK, (err) => {
    if (err) {
        console.log('File exist nahi karti');
    } else {
        console.log('File exist karti hai');
    }
});
```

---

## File Operations

### 1. fs.unlink() - File Delete karna

```javascript
const fs = require('fs');

fs.unlink('unwanted-file.txt', (err) => {
    if (err) {
        console.error('File delete karne mein error:', err);
        return;
    }
    console.log('File successfully delete ho gayi!');
});
```

### 2. fs.rename() - File Rename/Move karna

```javascript
const fs = require('fs');

// File rename karna
fs.rename('oldname.txt', 'newname.txt', (err) => {
    if (err) {
        console.error('Rename karne mein error:', err);
        return;
    }
    console.log('File rename ho gayi!');
});

// File move karna
fs.rename('file.txt', 'backup/file.txt', (err) => {
    if (err) throw err;
    console.log('File move ho gayi backup folder mein!');
});
```

### 3. fs.copyFile() - File Copy karna

```javascript
const fs = require('fs');

fs.copyFile('original.txt', 'copy.txt', (err) => {
    if (err) {
        console.error('Copy karne mein error:', err);
        return;
    }
    console.log('File successfully copy ho gayi!');
});
```

---

## Async vs Sync

**Explanation:** Async methods non-blocking hain (code rukta nahi), Sync methods blocking hain (code wait karta hai).

```javascript
const fs = require('fs');

console.log('1. Start');

// Async method - non-blocking
fs.readFile('large-file.txt', 'utf8', (err, data) => {
    console.log('3. Async file read complete');
});

console.log('2. Ye pehle print hoga async se');

// Sync method - blocking
console.log('4. Sync start');
try {
    const data = fs.readFileSync('another-file.txt', 'utf8');
    console.log('5. Sync file read complete');
} catch (err) {
    console.error('Sync error:', err);
}
console.log('6. Ye sync ke baad print hoga');
```

---

## Promises API

**Explanation:** Modern JavaScript mein promises use karne ke liye fs.promises use kar sakte hain.

```javascript
const fs = require('fs').promises;
// Ya phir: const fs = require('fs/promises');

// Promise chains
fs.readFile('example.txt', 'utf8')
    .then(data => {
        console.log('File content:', data);
        return fs.writeFile('output.txt', data.toUpperCase());
    })
    .then(() => {
        console.log('Uppercase file create ho gayi!');
    })
    .catch(err => {
        console.error('Error:', err);
    });

// Async/Await syntax
async function fileOperations() {
    try {
        // File read karna
        const data = await fs.readFile('input.txt', 'utf8');
        console.log('Original content:', data);
        
        // Process and write
        const processedData = data.replace(/old/g, 'new');
        await fs.writeFile('processed.txt', processedData);
        
        // File stats check karna
        const stats = await fs.stat('processed.txt');
        console.log('Processed file size:', stats.size, 'bytes');
        
    } catch (err) {
        console.error('Error in file operations:', err);
    }
}

fileOperations();
```

### Multiple Files Handle karna

```javascript
const fs = require('fs').promises;
const path = require('path');

async function processMultipleFiles() {
    try {
        // Directory ki saari files get karna
        const files = await fs.readdir('./data');
        
        // Sirf .txt files filter karna
        const textFiles = files.filter(file => path.extname(file) === '.txt');
        
        // All files parallel mein read karna
        const filePromises = textFiles.map(file => 
            fs.readFile(path.join('./data', file), 'utf8')
        );
        
        const fileContents = await Promise.all(filePromises);
        
        // Combine all contents
        const combinedContent = fileContents.join('\n---\n');
        
        // Combined file write karna
        await fs.writeFile('combined.txt', combinedContent);
        
        console.log(`${textFiles.length} files successfully combine ho gayin!`);
        
    } catch (err) {
        console.error('Error in processing multiple files:', err);
    }
}

processMultipleFiles();
```

---

## Error Handling

**Best Practices for Error Handling:**

```javascript
const fs = require('fs');

// Callback mein proper error handling
function readFileWithErrorHandling(filename) {
    fs.readFile(filename, 'utf8', (err, data) => {
        if (err) {
            // Different error types handle karna
            switch (err.code) {
                case 'ENOENT':
                    console.error('File exist nahi karti:', filename);
                    break;
                case 'EACCES':
                    console.error('File access permission nahi hai');
                    break;
                case 'EISDIR':
                    console.error('Ye ek directory hai, file nahi');
                    break;
                default:
                    console.error('Unknown error:', err.message);
            }
            return;
        }
        
        console.log('File successfully read ho gayi!');
        console.log('Content length:', data.length);
    });
}

// Promise-based error handling
async function safeFileOperation(filename) {
    try {
        // Pehle check karte hain file exist karti hai ya nahi
        await fs.promises.access(filename, fs.constants.F_OK);
        
        const data = await fs.promises.readFile(filename, 'utf8');
        return data;
        
    } catch (err) {
        if (err.code === 'ENOENT') {
            console.log('File nahi mili, default content return kar rahe hain');
            return 'Default content';
        }
        throw err; // Other errors ko re-throw karna
    }
}
```

---

## Practical Examples

### 1. File Backup System

```javascript
const fs = require('fs').promises;
const path = require('path');

async function createBackup(sourceFile) {
    try {
        const timestamp = new Date().toISOString().replace(/[:.]/g, '-');
        const ext = path.extname(sourceFile);
        const basename = path.basename(sourceFile, ext);
        const backupName = `${basename}-backup-${timestamp}${ext}`;
        
        await fs.copyFile(sourceFile, backupName);
        console.log(`Backup create ho gaya: ${backupName}`);
        
        return backupName;
    } catch (err) {
        console.error('Backup create karne mein error:', err);
        throw err;
    }
}

// Usage
createBackup('important-data.json');
```

### 2. Log File Manager

```javascript
const fs = require('fs').promises;
const path = require('path');

class LogManager {
    constructor(logDir = './logs') {
        this.logDir = logDir;
        this.ensureLogDir();
    }
    
    async ensureLogDir() {
        try {
            await fs.mkdir(this.logDir, { recursive: true });
        } catch (err) {
            console.error('Log directory create karne mein error:', err);
        }
    }
    
    async writeLog(level, message) {
        const timestamp = new Date().toISOString();
        const logEntry = `[${timestamp}] ${level.toUpperCase()}: ${message}\n`;
        
        const today = new Date().toISOString().split('T')[0];
        const logFile = path.join(this.logDir, `${today}.log`);
        
        try {
            await fs.appendFile(logFile, logEntry);
        } catch (err) {
            console.error('Log write karne mein error:', err);
        }
    }
    
    async readLogs(date) {
        const logFile = path.join(this.logDir, `${date}.log`);
        
        try {
            const logs = await fs.readFile(logFile, 'utf8');
            return logs.split('\n').filter(line => line.trim());
        } catch (err) {
            if (err.code === 'ENOENT') {
                return ['Is date ke liye koi logs nahi hain'];
            }
            throw err;
        }
    }
}

// Usage
const logger = new LogManager();
logger.writeLog('info', 'Application start ho gaya');
logger.writeLog('error', 'Database connection fail');
```

### 3. File Watcher

```javascript
const fs = require('fs');
const path = require('path');

function watchDirectory(dirPath) {
    console.log(`Directory watch kar rahe hain: ${dirPath}`);
    
    fs.watch(dirPath, (eventType, filename) => {
        if (filename) {
            const fullPath = path.join(dirPath, filename);
            
            fs.stat(fullPath, (err, stats) => {
                if (err) {
                    console.log(`File delete ho gayi: ${filename}`);
                    return;
                }
                
                if (eventType === 'rename') {
                    console.log(`File add/rename hui: ${filename}`);
                } else if (eventType === 'change') {
                    console.log(`File modify hui: ${filename} (Size: ${stats.size} bytes)`);
                }
            });
        }
    });
}

// Usage
watchDirectory('./watched-folder');
```

---

## Interview Questions

### Beginner Level Questions

**Q1: fs module kya hai aur iska use kya hai?**
**Answer:** fs (File System) module Node.js ka built-in module hai jo file system operations perform karne ke liye use hota hai. Iske through hum files ko read, write, create, delete kar sakte hain.

**Q2: fs.readFile() aur fs.readFileSync() mein kya difference hai?**
**Answer:** 
- `fs.readFile()` asynchronous hai, non-blocking operation hai
- `fs.readFileSync()` synchronous hai, blocking operation hai
- Async version callback ya promise use karta hai, sync version direct value return karta hai

```javascript
// Async
fs.readFile('file.txt', (err, data) => { /* callback */ });

// Sync
const data = fs.readFileSync('file.txt', 'utf8');
```

**Q3: File exist karne ka check kaise karte hain?**
**Answer:** `fs.access()` method use karte hain:

```javascript
fs.access('file.txt', fs.constants.F_OK, (err) => {
    if (err) {
        console.log('File exist nahi karti');
    } else {
        console.log('File exist karti hai');
    }
});
```

### Intermediate Level Questions

**Q4: Callback hell ko fs operations mein kaise avoid karein?**
**Answer:** Promises ya async/await use karein:

```javascript
// Callback hell
fs.readFile('input.txt', (err, data) => {
    if (err) throw err;
    fs.writeFile('output.txt', data, (err) => {
        if (err) throw err;
        fs.unlink('input.txt', (err) => {
            if (err) throw err;
            console.log('Done!');
        });
    });
});

// Async/await solution
async function fileOps() {
    const data = await fs.promises.readFile('input.txt');
    await fs.promises.writeFile('output.txt', data);
    await fs.promises.unlink('input.txt');
    console.log('Done!');
}
```

**Q5: Large files ko efficiently kaise handle karein?**
**Answer:** Streams use karein:

```javascript
const fs = require('fs');

// Large file ko chunks mein read karna
const readStream = fs.createReadStream('large-file.txt', {
    encoding: 'utf8',
    highWaterMark: 16 * 1024 // 16KB chunks
});

readStream.on('data', (chunk) => {
    console.log(`Chunk received: ${chunk.length} characters`);
});

readStream.on('end', () => {
    console.log('File reading complete');
});
```

**Q6: fs.writeFile() aur fs.appendFile() mein difference?**
**Answer:**
- `writeFile()` file ko completely overwrite kar deta hai
- `appendFile()` existing content ke end mein add karta hai

### Advanced Level Questions

**Q7: File permissions aur security kaise handle karein?**
**Answer:** 

```javascript
// File permissions check karna
fs.access('secret.txt', fs.constants.R_OK | fs.constants.W_OK, (err) => {
    if (err) {
        console.log('Read/Write permission nahi hai');
    } else {
        console.log('Read/Write permission hai');
    }
});

// File permissions set karna
fs.chmod('file.txt', 0o644, (err) => {
    if (err) throw err;
    console.log('Permissions update ho gaye');
});
```

**Q8: Multiple files ko parallel mein kaise process karein?**
**Answer:**

```javascript
const fs = require('fs').promises;

async function processFilesParallel(filenames) {
    try {
        // Parallel processing
        const promises = filenames.map(filename => 
            fs.readFile(filename, 'utf8')
        );
        
        const results = await Promise.all(promises);
        return results;
    } catch (err) {
        console.error('Error in parallel processing:', err);
    }
}

// Serial processing ke liye
async function processFilesSerial(filenames) {
    const results = [];
    for (const filename of filenames) {
        try {
            const data = await fs.readFile(filename, 'utf8');
            results.push(data);
        } catch (err) {
            console.error(`Error reading ${filename}:`, err);
        }
    }
    return results;
}
```

**Q9: Memory efficient file copying kaise karein?**
**Answer:** Streams use karein:

```javascript
const fs = require('fs');

function copyFileEfficiently(source, destination) {
    return new Promise((resolve, reject) => {
        const readStream = fs.createReadStream(source);
        const writeStream = fs.createWriteStream(destination);
        
        readStream.pipe(writeStream);
        
        writeStream.on('finish', resolve);
        writeStream.on('error', reject);
        readStream.on('error', reject);
    });
}

// Usage
copyFileEfficiently('large-source.txt', 'large-copy.txt')
    .then(() => console.log('File efficiently copy ho gayi!'))
    .catch(err => console.error('Copy error:', err));
```

**Q10: Directory recursively kaise traverse karein?**
**Answer:**

```javascript
const fs = require('fs').promises;
const path = require('path');

async function traverseDirectory(dirPath, callback) {
    try {
        const items = await fs.readdir(dirPath, { withFileTypes: true });
        
        for (const item of items) {
            const fullPath = path.join(dirPath, item.name);
            
            if (item.isDirectory()) {
                await traverseDirectory(fullPath, callback); // Recursive call
            } else {
                await callback(fullPath, item);
            }
        }
    } catch (err) {
        console.error(`Error traversing ${dirPath}:`, err);
    }
}

// Usage
traverseDirectory('./my-project', async (filePath, fileInfo) => {
    if (path.extname(filePath) === '.js') {
        const stats = await fs.stat(filePath);
        console.log(`JS File: ${filePath} (${stats.size} bytes)`);
    }
});
```

### Expert Level Questions

**Q11: File system performance optimization techniques?**
**Answer:**

```javascript
// 1. Batch operations
async function batchFileOperations(operations) {
    const BATCH_SIZE = 10;
    const results = [];
    
    for (let i = 0; i < operations.length; i += BATCH_SIZE) {
        const batch = operations.slice(i, i + BATCH_SIZE);
        const batchResults = await Promise.all(batch);
        results.push(...batchResults);
        
        // Rate limiting
        if (i + BATCH_SIZE < operations.length) {
            await new Promise(resolve => setTimeout(resolve, 100));
        }
    }
    
    return results;
}

// 2. Caching file stats
const statsCache = new Map();

async function getCachedStats(filePath) {
    if (statsCache.has(filePath)) {
        const cached = statsCache.get(filePath);
        const now = Date.now();
        
        // 5 minute cache
        if (now - cached.timestamp < 5 * 60 * 1000) {
            return cached.stats;
        }
    }
    
    const stats = await fs.promises.stat(filePath);
    statsCache.set(filePath, {
        stats,
        timestamp: Date.now()
    });
    
    return stats;
}
```

**Q12: Custom file system wrapper class banayein?**
**Answer:**

```javascript
const fs = require('fs').promises;
const path = require('path');
const EventEmitter = require('events');

class FileSystemManager extends EventEmitter {
    constructor(options = {}) {
        super();
        this.basePath = options.basePath || process.cwd();
        this.encoding = options.encoding || 'utf8';
        this.backupEnabled = options.backupEnabled || false;
    }
    
    // Safe file read with error handling
    async safeReadFile(filePath) {
        const fullPath = path.resolve(this.basePath, filePath);
        
        try {
            this.emit('operation:start', 'read', fullPath);
            
            const data = await fs.readFile(fullPath, this.encoding);
            
            this.emit('operation:success', 'read', fullPath);
            return data;
            
        } catch (err) {
            this.emit('operation:error', 'read', fullPath, err);
            
            if (err.code === 'ENOENT') {
                throw new Error(`File not found: ${filePath}`);
            }
            throw err;
        }
    }
    
    // Safe file write with backup
    async safeWriteFile(filePath, data) {
        const fullPath = path.resolve(this.basePath, filePath);
        
        try {
            // Create backup if enabled and file exists
            if (this.backupEnabled) {
                try {
                    await fs.access(fullPath);
                    const backupPath = `${fullPath}.backup`;
                    await fs.copyFile(fullPath, backupPath);
                    this.emit('backup:created', backupPath);
                } catch (err) {
                    // File doesn't exist, no backup needed
                }
            }
            
            this.emit('operation:start', 'write', fullPath);
            
            // Ensure directory exists
            await fs.mkdir(path.dirname(fullPath), { recursive: true });
            
            await fs.writeFile(fullPath, data, this.encoding);
            
            this.emit('operation:success', 'write', fullPath);
            
        } catch (err) {
            this.emit('operation:error', 'write', fullPath, err);
            throw err;
        }
    }
    
    // Atomic file operations
    async atomicWrite(filePath, data) {
        const fullPath = path.resolve(this.basePath, filePath);
        const tempPath = `${fullPath}.tmp`;
        
        try {
            await fs.writeFile(tempPath, data, this.encoding);
            await fs.rename(tempPath, fullPath);
            
            this.emit('operation:success', 'atomic-write', fullPath);
            
        } catch (err) {
            // Cleanup temp file on error
            try {
                await fs.unlink(tempPath);
            } catch (cleanupErr) {
                // Ignore cleanup errors
            }
            
            this.emit('operation:error', 'atomic-write', fullPath, err);
            throw err;
        }
    }
}

// Usage
const fsManager = new FileSystemManager({
    basePath: './data',
    backupEnabled: true
});

fsManager.on('operation:success', (operation, filePath) => {
    console.log(`✅ ${operation} successful: ${filePath}`);
});

fsManager.on('operation:error', (operation, filePath, error) => {
    console.error(`❌ ${operation} failed: ${filePath}`, error.message);
});

// Test the manager
async function testFSManager() {
    try {
        await fsManager.safeWriteFile('test.txt', 'Hello World!');
        const data = await fsManager.safeReadFile('test.txt');
        console.log('Data:', data);
        
        await fsManager.atomicWrite('atomic-test.txt', 'Atomic operation!');
    } catch (err) {
        console.error('Test failed:', err);
    }
}

testFSManager();
```

### Performance & Best Practices Questions

**Q13: fs operations mein memory leaks kaise avoid karein?**
**Answer:**

```javascript
const fs = require('fs');

// ❌ Bad practice - streams ko properly close nahi kar rahe
function badStreamHandling() {
    const stream = fs.createReadStream('large-file.txt');
    // Stream close nahi kiya - memory leak!
}

// ✅ Good practice - proper cleanup
function goodStreamHandling() {
    return new Promise((resolve, reject) => {
        const stream = fs.createReadStream('large-file.txt');
        let data = '';
        
        stream.on('data', chunk => data += chunk);
        stream.on('end', () => {
            stream.destroy(); // Cleanup
            resolve(data);
        });
        stream.on('error', err => {
            stream.destroy(); // Cleanup on error
            reject(err);
        });
        
        // Timeout ke baad cleanup
        setTimeout(() => {
            if (!stream.destroyed) {
                stream.destroy();
                reject(new Error('Stream timeout'));
            }
        }, 30000);
    });
}
```

**Q14: Error handling best practices?**
**Answer:**

```javascript
const fs = require('fs').promises;

// Comprehensive error handling
async function robustFileOperation(filePath, operation) {
    const maxRetries = 3;
    let attempt = 0;
    
    while (attempt < maxRetries) {
        try {
            switch (operation.type) {
                case 'read':
                    return await fs.readFile(filePath, 'utf8');
                    
                case 'write':
                    await fs.writeFile(filePath, operation.data);
                    return 'success';
                    
                default:
                    throw new Error('Unknown operation type');
            }
            
        } catch (err) {
            attempt++;
            
            // Specific error handling
            switch (err.code) {
                case 'ENOENT':
                    if (operation.type === 'write') {
                        // Create directory if it doesn't exist
                        await fs.mkdir(path.dirname(filePath), { recursive: true });
                        continue; // Retry
                    }
                    throw new Error(`File not found: ${filePath}`);
                    
                case 'EACCES':
                    throw new Error(`Permission denied: ${filePath}`);
                    
                case 'EMFILE':
                case 'ENFILE':
                    // Too many open files - wait and retry
                    if (attempt < maxRetries) {
                        await new Promise(resolve => setTimeout(resolve, 1000 * attempt));
                        continue;
                    }
                    throw new Error('Too many open files');
                    
                case 'ENOSPC':
                    throw new Error('No space left on device');
                    
                default:
                    if (attempt < maxRetries) {
                        // Generic retry with exponential backoff
                        await new Promise(resolve => 
                            setTimeout(resolve, 1000 * Math.pow(2, attempt))
                        );
                        continue;
                    }
                    throw err;
            }
        }
    }
    
    throw new Error(`Operation failed after ${maxRetries} attempts`);
}
```

---

## Summary - Khalas!

**fs Module ke Key Points:**
1. **Async vs Sync:** Hamesha async methods prefer karein production mein
2. **Error Handling:** Proper error handling zaroori hai
3. **Promises:** Modern code ke liye fs.promises use karein
4. **Performance:** Large files ke liye streams use karein  
5. **Security:** File permissions aur path validation important hai

**Best Practices:**
- Hamesha error handling karein
- Large files ke liye streams use karein
- Async operations prefer karein
- Path validation karein security ke liye
- Proper cleanup karein resources ka

**Common Pitfalls se bachein:**
- Sync methods production mein avoid karein
- Error handling skip na karein
- Memory leaks se bachein
- File descriptors properly close karein

Is documentation mein aap ne Node.js fs module ki complete understanding hasil ki hai. Practice karte rahiye aur real projects mein implement kariye!

---

**Happy Coding! 🚀**
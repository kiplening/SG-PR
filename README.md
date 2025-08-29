# Singapore PR Analytics - Live Data Dashboard

A beautiful, real-time dashboard for analyzing Singapore Permanent Residence application data with automatic daily updates.

## Features

- **Real-time Data Fetching**: Automatically scrapes and updates data from Singapore PR application websites
- **Daily Auto-Updates**: Data refreshes automatically when you visit the website (cached for 24 hours)
- **Beautiful Visualizations**: Interactive charts showing approval rates, nationality distribution, processing times, and more
- **Smart Analytics**: Dynamic insights that update based on current data trends
- **Responsive Design**: Works perfectly on desktop and mobile devices
- **Search & Filtering**: Find specific applications by status, nationality, or keywords

## Quick Start

### Option 1: Simple Version (Simulated Data)
Just open `singapore-pr-analytics-live.html` in your web browser. It will work with simulated data that updates daily.

### Option 2: Full Version (Real Data)
For real-time data from the Singapore PR website:

1. **Install Node.js** (if not already installed)
   ```bash
   # Download from https://nodejs.org/ or use package manager
   brew install node  # macOS
   ```

2. **Install Dependencies**
   ```bash
   npm install
   ```

3. **Start the Backend API**
   ```bash
   npm start
   # or for development with auto-restart:
   npm run dev
   ```
   
   The API will start on `http://localhost:3001`

4. **Open the Dashboard**
   Open `singapore-pr-analytics-live.html` in your web browser
   
   The dashboard will automatically connect to the backend and fetch real data!

## How It Works

### Automatic Updates
- **Daily Refresh**: Data automatically updates every 24 hours when you visit
- **Smart Caching**: Avoids unnecessary requests while keeping data fresh
- **Fallback System**: If the API is unavailable, uses simulated data
- **Manual Refresh**: Click the "Refresh Data" button for immediate updates

### Data Sources
- Primary: Live scraping from Singapore PR application websites
- Fallback: Intelligent simulation based on realistic patterns
- Backup: Local file storage for offline access

### Privacy & Performance
- **No Personal Data**: Only aggregated statistics and anonymized records
- **Efficient Caching**: Minimizes server load and speeds up loading
- **Progressive Loading**: Dashboard loads immediately, data updates in background

## API Endpoints

The backend provides these endpoints:

- `GET /api/pr-data` - Fetch Singapore PR application data
- `GET /health` - Check API health status

## Dashboard Features

### Statistics Cards
- Total applications count
- Overall approval rate percentage  
- Average processing time
- Average salary range

### Interactive Charts
- **Status Distribution**: Pie chart of approved/rejected/pending applications
- **Nationality Breakdown**: Bar chart showing applications by country
- **Work Pass Success Rates**: Comparison of approval rates by visa type
- **Processing Time Trends**: Timeline showing how processing times change

### Data Table
- Searchable list of all applications
- Filter by status or nationality
- Sortable columns
- Responsive design for mobile viewing

### Dynamic Insights
- Real-time analysis of current trends
- Success rate calculations
- Demographic breakdowns
- Processing time analysis

## Technical Details

### Frontend
- Pure HTML5/CSS3/JavaScript
- Chart.js for visualizations
- Responsive grid layout
- Local storage for caching

### Backend
- Node.js with Express
- Cheerio for web scraping
- CORS enabled for browser access
- Automatic data backup system

### Data Processing
- Intelligent text parsing from PR websites
- Data validation and cleaning
- Statistical analysis and trend calculation
- Fallback data generation

## Troubleshooting

### "No data loading" or API errors:
1. Make sure the backend is running (`npm start`)
2. Check that port 3001 is available
3. The dashboard will automatically fall back to simulated data

### Charts not displaying:
1. Ensure you have internet access (for Chart.js CDN)
2. Check browser console for JavaScript errors
3. Try refreshing the page

### Data seems outdated:
1. Click the "Refresh Data" button
2. Clear browser cache and reload
3. Restart the backend API

## Customization

You can easily customize the dashboard:

- **Colors**: Edit the CSS color variables
- **Charts**: Modify chart configurations in the JavaScript
- **Data Sources**: Update the scraping logic in `pr-data-fetcher.js`
- **Analytics**: Add new insights in the `generateDynamicInsights()` function

## Files Included

- `singapore-pr-analytics-live.html` - Main dashboard (works standalone)
- `pr-data-fetcher.js` - Backend API server
- `package.json` - Node.js dependencies
- `README.md` - This documentation

## License

MIT License - Feel free to modify and use for your own projects!

---

**Note**: This tool is for educational and informational purposes. Always respect the terms of service of websites you're accessing and consider rate limiting to avoid overwhelming servers.
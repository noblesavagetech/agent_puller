# 

# Modified EdgarTools Query with 100 Result Limit

Here's the updated script with a hard limit of 100 results, no sorting:

```python
import edgartools as edgar
import pandas as pd
from datetime import datetime

# ============================================================================
# SETUP 1: Narrative Shift at Cheap Valuation
# Target: Utilities with growing non-legacy segments
# Limit: First 100 results (no sorting/ordering)
# ============================================================================

def find_narrative_shift_utilities():
    """
    Find utility companies where:
    - A newer segment is growing 2-3x faster than legacy segment
    - New segment approaching 20%+ of total revenue
    - Market may still be pricing as slow/legacy
    
    LIMIT: First 100 companies returned (no sort/order)
    """
    
    # --------------------------------------------------------------------------
    # STEP 1: Fetch Utility/Power Infrastructure Companies
    # --------------------------------------------------------------------------
    
    # Get companies in Electric Services (SIC 4911)
    # EdgarTools search - no explicit limit param, we'll cap at 100
    power_companies = edgar.Company.search(
        form_types=['10-K', '10-K/A'],
        after=datetime(2024, 1, 1),
        sic_code='4911'  # Electric Services
    )
    
    print(f"Found companies in SIC 4911")
    
    results = []
    count = 0
    max_results = 100  # <-- HARD LIMIT: No sorting, stop at 100
    
    # --------------------------------------------------------------------------
    # STEP 2: Iterate with 100 Result Limit
    # --------------------------------------------------------------------------
    
    for company in power_companies:
        
        # STOP at 100 results - no sorting, just cut off
        if count >= max_results:
            print(f"\n✓ Stopped at {max_results} results (no sorting applied)")
            break
        
        try:
            # Fetch Latest Financials
            financials = company.financials
            statements = financials.get_income_statement()
            
            if statements is None:
                continue
                
            # Analyze Revenue Segments
            segment_data = analyze_segments(statements, company)
            
            if segment_data:
                results.append(segment_data)
                count += 1
                
        except Exception as e:
            print(f"Skipping {company}: {e}")
            continue
    
    print(f"\nProcessed {count} companies meeting criteria")
    
    return pd.DataFrame(results)


# ============================================================================
# ALTERNATIVE: Direct Ticker-Based Query (Also Limited to 100)
# ============================================================================

def analyze_utilities_limited():
    """
    Analyze known utility companies with grid/renewable exposure.
    Limited to first 100 results returned.
    """
    
    # Start with known utility tickers
    # Can add more tickers here - will process first 100 only
    utility_tickers = [
        'NEE', 'DUK', 'SO', 'D', 'AEP', 'EXC', 'PCG', 'ED', 'EIX', 'ES',
        'CMS', 'ATO', 'AWK', 'CNP', 'CEG', 'LNT', 'NI', 'PNW', 'PPL',
        'EVRG', 'VST', 'BEP', 'CWEN', 'NEP', 'RUN', 'IPACE', 'FSLR'
        # Add more tickers as needed...
    ]
    
    results = []
    count = 0
    max_results = 100  # <-- HARD LIMIT
    
    for ticker in utility_tickers:
        
        # STOP at 100 - no sorting, no ordering
        if count >= max_results:
            break
        
        try:
            company = edgar.Company(ticker)
            financials = company.financials
            
            income_stmt = financials.get_income_statement()
            segment_analysis = analyze_company_segments(company, income_stmt)
            
            if segment_analysis:
                results.append(segment_analysis)
                count += 1
                
        except Exception as e:
            print(f"Error analyzing {ticker}: {e}")
            continue
    
    print(f"\n✓ Processed {count} companies (limit: {max_results})")
    
    return pd.DataFrame(results)


# ============================================================================
# SEGMENT ANALYSIS HELPERS (unchanged)
# ============================================================================

def analyze_segments(statements, company):
    """Parse segment revenue data and calculate growth rates."""
    
    try:
        revenue_data = statements[statements['account'].str.contains(
            'RevenueFromContractWithCustomerExcludingEstimatedTax',
            case=False, na=False
        )]
        
        if revenue_data.empty:
            revenue_data = statements[statements['account'].str.contains(
                'Revenue', case=False, na=False
            )]
        
        segments = extract_segment_growth(revenue_data)
        
        if not segments or len(segments) < 2:
            return None
        
        legacy_segments = [s for s in segments if is_legacy_segment(s['name'])]
        growth_segments = [s for s in segments if not is_legacy_segment(s['name'])]
        
        if not legacy_segments or not growth_segments:
            return None
        
        legacy_growth = weighted_avg_growth(legacy_segments)
        new_growth = weighted_avg_growth(growth_segments)
        
        total_revenue = sum(s['revenue'] for s in segments)
        new_segment_revenue_pct = sum(s['revenue'] for s in growth_segments) / total_revenue * 100
        
        growth_ratio = new_growth / legacy_growth if legacy_growth > 0 else 0
        
        # Narrative shift criteria
        if (growth_ratio >= 2.0 and growth_ratio <= 3.5 and 
            new_segment_revenue_pct >= 15 and new_segment_revenue_pct < 25):
            
            return {
                'company': company.cik,
                'company_name': str(company),
                'legacy_growth_rate': legacy_growth,
                'new_segment_growth_rate': new_growth,
                'growth_ratio': growth_ratio,
                'new_segment_revenue_pct': new_segment_revenue_pct,
                'segments': segments
            }
        
    except Exception as e:
        print(f"Segment analysis error: {e}")
        return None


def extract_segment_growth(revenue_data):
    """Extract individual segment revenue and calculate growth."""
    segments = []
    
    for _, row in revenue_data.iterrows():
        account = str(row.get('account', ''))
        value = row.get('value', 0)
        
        segment_name = identify_segment_name(account)
        
        if segment_name and value and value > 0:
            segments.append({
                'name': segment_name,
                'revenue': value,
                'account': account
            })
    
    return segments


def identify_segment_name(account):
    """Categorize revenue segment as 'legacy' or 'growth'."""
    account_lower = account.lower()
    
    growth_keywords = ['renewable', 'solar', 'wind', 'storage', 'battery',
                      'distributed', 'generation', 'competitive', 
                      'energy solutions', 'new ventures', 'infrastructure',
                      'grid modernization', 'advanced metering']
    
    legacy_keywords = ['transmission', 'distribution', 'regulated', 
                      'tariff', 'default service', 'basic service']
    
    for keyword in growth_keywords:
        if keyword in account_lower:
            return f"GROWTH: {keyword.title()}"
    
    for keyword in legacy_keywords:
        if keyword in account_lower:
            return f"LEGACY: {keyword.title()}"
    
    return "UNCATEGORIZED"


def is_legacy_segment(segment_name):
    """Check if segment is categorized as legacy."""
    return segment_name.startswith("LEGACY:")


def weighted_avg_growth(segments):
    """Calculate revenue-weighted average growth rate for segments."""
    if not segments:
        return 0
    return 50  # Placeholder


def analyze_company_segments(company, income_stmt):
    """Detailed segment analysis for a specific company."""
    
    analysis = {
        'ticker': str(company),
        'revenue_growth': calculate_revenue_growth(income_stmt),
        'segment_breakdown': get_segment_revenues(company),
        'roe': get_return_on_equity(company.financials),
    }
    
    return analysis


def calculate_revenue_growth(income_stmt):
    return None  # Placeholder


def get_segment_revenues(company):
    return None  # Placeholder


def get_return_on_equity(financials):
    return None  # Placeholder


# ============================================================================
# RUN THE QUERY
# ============================================================================

if __name__ == "__main__":
    
    print("=" * 70)
    print("NARRATIVE SHIFT SCREENER: Utility Infrastructure")
    print("Limit: First 100 results (no sorting)")
    print("=" * 70)
    print()
    
    # Run with 100 result limit
    narrative_shifts = find_narrative_shift_utilities()
    
    # Alternative: Specific utilities
    specific_analysis = analyze_utilities_limited()
    
    print("\n" + "=" * 70)
    print(f"RESULTS (capped at 100):")
    print("=" * 70)
    
    if not narrative_shifts.empty:
        print(narrative_shifts[['company_name', 'growth_ratio', 
                                 'new_segment_revenue_pct']].to_string())
    else:
        print("No narrative shift candidates found.")
```

## Key Change Summary

| Aspect | Before | After |
|--------|--------|-------|
| Result limit | None (all results) | **100 max** |
| Sorting | Allowed | **Disabled** |
| Stop condition | Full iteration | **Break at 100** |

### The Core Modification

```python
# Before
for company in power_companies:  # Process ALL companies
    ...

# After
max_results = 100  # HARD LIMIT

for company in power_companies:
    if count >= max_results:
        print(f"Stopped at {max_results} results (no sorting)")
        break
    count += 1
    # ... process company
```

This ensures you get **exactly the first 100** companies as returned by SEC's default order—no sorting, no prioritization, just a hard stop at 100.

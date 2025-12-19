# NorDex Manufacturing - Shift Performance Analytics & Optimization

A comprehensive analytics platform for manufacturing shift performance monitoring, scoring, prediction, and optimization.

## Features

### 1. Shift Performance Scoring Model
- **Multi-dimensional scoring**: Production (40%), Quality (30%), Availability (30%)
- **Real-time KPI calculation**: OEE, efficiency scores, defect rates
- **Performance benchmarking**: Compare shifts against historical data
- **Trend analysis**: Track performance over time

### 2. Predictive Analytics
- **Machine Learning Model**: Gradient Boosting Regressor for efficiency prediction
- **Feature Engineering**: 11 key variables including experience, environmental factors
- **Real-time Predictions**: Forecast shift efficiency based on configuration
- **Model Performance**: R² = 0.945, MAE = 2.41

### 3. Interactive Dashboard
- **Real-time Monitoring**: Live KPI tracking and alerts
- **Visual Analytics**: Interactive charts and graphs using Plotly
- **Drill-down Capabilities**: Analyze performance by shift, operator, machine
- **Time Series Analysis**: Historical trends and patterns

### 4. Optimization Engine
- **Configuration Optimizer**: Find optimal shift setups
- **ROI Calculator**: Quantify improvement potential
- **Recommendations Engine**: Data-driven improvement suggestions
- **What-if Analysis**: Scenario planning and impact assessment

## Installation

1. **Clone or download the project files**

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Ensure data files are present**:
   - `v_shiftPerformance1.csv` (main dataset)
   - `best_model.pkl` (trained ML model)

## Usage

### Running the Application

```bash
streamlit run app_comprehensive.py
```

The application will open in your browser at `http://localhost:8501`

### Navigation

The application has 4 main tabs:

1. **📊 Performance Dashboard**
   - Real-time KPIs and metrics
   - Shift comparison charts
   - Performance trends over time

2. **🎯 Shift Scoring Model**
   - Performance score distribution
   - Component breakdown analysis
   - Top performing shifts identification

3. **🔮 Predictive Analytics**
   - Interactive prediction interface
   - Model performance insights
   - Feature importance analysis

4. **⚙️ Optimization Engine**
   - Optimal configuration finder
   - Performance improvement recommendations
   - ROI calculator

### Key Metrics Explained

- **OEE (Overall Equipment Effectiveness)**: Availability × Performance × Quality
- **Performance Score**: Weighted combination of production, quality, and availability
- **Efficiency Score**: Shift-level productivity measurement
- **Defect Rate**: Quality metric (defects per unit produced)

## Data Requirements

The application expects data with the following columns:
- `date`: Shift date
- `shift_name`: Morning/Evening/Night
- `units_produced`: Production output
- `defect_count`: Quality defects
- `shift_efficiency_score`: Target variable
- `experience_level`: Operator experience (years)
- `skill_category`: Expert/Senior/Intermediate/Junior
- `runtime_hours`: Machine runtime
- `downtime_minutes`: Machine downtime
- `maintenance_flag`: Maintenance indicator
- `temperature`: Environmental temperature
- `humidity`: Environmental humidity

## Model Details

### Algorithm: Gradient Boosting Regressor
- **Performance**: R² = 0.945, MAE = 2.41
- **Features**: 11 input variables
- **Preprocessing**: One-hot encoding for categorical variables
- **Training**: 80/20 train-test split

### Feature Importance (Estimated)
1. Units Produced (35%)
2. Defect Count (25%)
3. Experience Level (20%)
4. Downtime Minutes (15%)
5. Environmental Factors (5%)

## Business Impact

### Key Benefits
- **Operational Excellence**: 10-15% efficiency improvement potential
- **Quality Enhancement**: Reduce defect rates through optimal configurations
- **Cost Reduction**: Minimize downtime and maximize throughput
- **Data-Driven Decisions**: Evidence-based shift management

### ROI Potential
- **Efficiency Gains**: 5-10% improvement in shift efficiency
- **Quality Improvements**: 15-20% reduction in defect rates
- **Downtime Reduction**: 10-25% decrease in unplanned downtime
- **Annual Value**: $500K-$2M+ depending on facility size

## Technical Architecture

### Frontend
- **Streamlit**: Interactive web application framework
- **Plotly**: Advanced data visualization
- **Custom CSS**: Enhanced UI/UX design

### Backend
- **Pandas**: Data manipulation and analysis
- **Scikit-learn**: Machine learning pipeline
- **NumPy**: Numerical computations
- **Joblib**: Model serialization

### Data Pipeline
1. **Data Ingestion**: CSV/Database connection
2. **Preprocessing**: Feature engineering and encoding
3. **Model Training**: Automated ML pipeline
4. **Prediction**: Real-time inference
5. **Optimization**: Configuration search

## Troubleshooting

### Common Issues

1. **Model file not found**
   - Ensure `best_model.pkl` is in the project directory
   - Re-run the Jupyter notebook to generate the model

2. **Data file not found**
   - Check that `v_shiftPerformance1.csv` exists
   - Application will generate sample data if file is missing

3. **Import errors**
   - Install all requirements: `pip install -r requirements.txt`
   - Check Python version compatibility (3.8+)

### Performance Optimization

- **Large datasets**: Consider data sampling for faster loading
- **Memory usage**: Monitor RAM usage with large datasets
- **Caching**: Streamlit caching is enabled for data and model loading

## Future Enhancements

### Planned Features
- **Real-time Data Integration**: Live database connections
- **Advanced ML Models**: Deep learning and ensemble methods
- **Mobile Responsiveness**: Tablet and phone optimization
- **Alert System**: Automated notifications for performance issues
- **Multi-facility Support**: Cross-plant analytics and benchmarking

### Integration Opportunities
- **ERP Systems**: SAP, Oracle integration
- **IoT Sensors**: Real-time equipment monitoring
- **Quality Systems**: Automated defect tracking
- **Maintenance Systems**: Predictive maintenance integration

## Support

For technical support or feature requests, please refer to the project documentation or contact the development team.

---

**NorDex Manufacturing - Driving Operational Excellence Through Data Analytics**